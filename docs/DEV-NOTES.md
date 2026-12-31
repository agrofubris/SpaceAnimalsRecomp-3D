# recomp/ — static ARM64 → C++ recompiler (Phases 1 to 4)

> English translation of [DEV-NOTES-fr.md](DEV-NOTES-fr.md), the notes written in French during development.
> Both files are updated together; if they differ, the French text is the reference.

Recompiler for the native Windows x86-64 port of the Switch 2 title described in
`../NOTES.md`: ARM64 → C++ core with its differential validation test bench against Unicorn
(Phase 1), then a native executable that loads all the recompiled modules and emulates the
Horizon kernel and the system services (Phase 2), then graphics startup with NVN in HLE, a host
window and a render loop that presents frames (Phase 3), and then execution of NVN rendering on
Vulkan with shader translation (Phase 4, in progress). See the dedicated sections below.

> **Private.** `out/`, `build/` and `bench/results/` are derived from the game (generated code,
> objects, executable, traces, memory states) and must never be distributed. Only the Python
> sources and the runtime (`a64/`, `runtime/`, `bench/*.py`, `*.py`) are generic.

## Directory layout

| Path | Role |
|---|---|
| `recomp.py` | CLI: `gen <module>` (C++ generation), `stats <module>` (decoder coverage) |
| `build.py` | parallel g++ compilation with a per-file cache (`.dll`, `.exe` or objects) |
| `a64/module.py` | loading of a `work/*.bin` image: MOD0, `.dynamic`, symbols, relocations (RELA, JMPREL, **RELR**), functions via `.eh_frame_hdr` |
| `a64/translate.py` | decoder + A64 translation: integer / branches / system / memory / atomics |
| `a64/simd.py` | scalar FP and AdvSIMD (NEON), structure loads/stores |
| `a64/jumptable.py` | recovery of LLVM jump tables (local `switch`) |
| `a64/codegen.py` | function discovery, emission of the bodies, dispatch table, stream mode |
| `runtime/cpu.h` | `CPUState`, guest memory, flags, LSE atomics, TRACE / CHECK_RET / MUSTTAIL macros |
| `runtime/simd.h`, `runtime/fp.cpp` | exact ARM FP semantics (NaN, min/max, FMA, conversions, FRECPE/FRSQRTE…) |
| `runtime/runtime.cpp` | dispatch of indirect jumps, svc, errors, sysregs; in test bench mode: trace and C API |
| `bench/guest.py` | guest memory at a fixed address in the Python process, shared state, Unicorn |
| `bench/harness.py` | test bench: `func` (whole functions, step-by-step trace) and `fuzz` (instruction by instruction) |
| `bench/run_all.py` | full validation suite → `bench/results/validation.log` |
| `fullbuild.py` | **Phase 2**: full build of a module (parallel discovery, balanced batches, generation + compilation, sources deleted after compilation) → `build/full/<module>/`, + `build/full/manifest.txt` |
| `link.py` | **Phase 2**: linking of `build/full/recomp_main.exe` (modules + runtime + host layer) |
| `runtime/os/hos.h` | "Horizon" host layer: guest memory layout, modules, kernel, IPC (never included by the generated code) |
| `runtime/os/memory.cpp` | reservation of the guest space at a fixed address, region map (state/perm/attributes) |
| `runtime/os/loader.cpp` | native loader (replaces rtld): mapping, RELA/JMPREL/RELR/TLSDESC relocations, global scope, symbolization |
| `runtime/os/kernel.cpp` | emulated kernel: handles, host threads, mutexes/condvars/address arbiter, events, memory, GetInfo |
| `runtime/os/ipc.cpp`, `ipc.h` | HIPC/CMIF IPC (domains, control) and TIPC, `sm:`, logged stub services |
| `runtime/os/svc_*.cpp` | HLE services: applets (`appletOE`), `lm`, time (`time:*`), files (`fsp-srv`, virtual romfs), parental controls, `aoc:u`, accounts/network, **input (`hid`)**, **sockets (`bsd`)** |
| `runtime/os/host_main.cpp` | `main()`: log, crash handler (guest call stack), rtld-style startup, diagnostic options |
| `runtime/os/hle_gfx.cpp` | **Phase 3**: `nn::gs` bypassed, fake `nn::vi`, **NVN in HLE** (native functions + named stubs), no camera |
| `runtime/os/present.cpp`, `gfx.h` | **Phase 3**: Win32 host window (GDI) paced at 60 Hz, frame counter |
| `runtime/os/input.cpp` | **Phase 3**: host keyboard + XInput controller for the emulated controller |
| `runtime/os/hle_os.cpp` | **Phase 3**: `nn::os` fibers and engine coroutines → Windows fibers; neutralization of namespaces (`nn::chat`) |
| `runtime/os/hle_audio.cpp` | **Phase 3**: `nn::audio` output streams (buffers, mixer, gain), hardware Opus decoder (silence) |
| `runtime/os/audio_out.cpp`, `audio_out.h` | Windows audio output (WASAPI): the sound card's clock drains the game's streams |
| `hooks.txt` | guest functions whose **direct** calls go through the dispatch (so that they can be replaced by native ones) |

## Usage

```bash
python recomp.py gen rtld                      # → out/rtld/*.cpp (whole module)
python recomp.py gen main --funcs 3000 --out out/main_lot1   # first batch of main
python recomp.py gen main --stream --no-comments               # whole main, bounded memory (~4 GB of C++)
python build.py out/rtld build/rtld.dll -O 2   # compiles (runtime included)
python bench/harness.py func rtld --trials 16  # whole-function differential
python bench/harness.py fuzz main --sample 20000 --fp-only    # FP/NEON fuzzing of main
python bench/run_all.py                        # everything (≈ 15 min)
```

## Execution model

* **One guest function = one C++ function** `void f_<address>(CPUState* ctx)`. The functions
  come from `.eh_frame_hdr` (248,842 for main), supplemented by the targets of `bl`/`b`, the
  exported symbols, `DT_INIT/FINI` and all the pointers relocated into `.text` (vtables…). An
  entry in the middle of a function yields a copy of the suffix (190 in the first 23,000
  functions of main); a function without an FDE (PLT stubs) is delimited by reachability.
* **Branches**: internal → `goto L_<addr>`; `b`/`b.cond` to another function → **guaranteed**
  tail call (`[[gnu::musttail]]`, gcc ≥ 15 / clang); `bl` → `x30 = return address` then a direct
  call; `ret` → `return`; `blr` → `rt_call` (binary search in the dispatch table); `br` → local
  `switch` if a jump table is recognized, otherwise `rt_tailcall`.
* **State**: `ctx->x[0..30]`, `ctx->sp`, separate flags `nf/zf/cf/vf` (0/1), `ctx->v[32]`
  (V128), `fpcr/fpsr`, `tpidr_el0/tpidrro_el0`, exclusive monitor. Layout frozen
  (`static_assert`) and reproduced by the test bench.
* **Memory**: identity guest address == host address (`RECOMP_MEM_OFFSET` option). The modules
  are loaded at fixed bases (`a64/module.py`, `DEFAULT_BASES`: 0x71xxxxxxxx, free in a Windows
  process), the emitted code contains absolute addresses. Unaligned accesses via `memcpy` (free
  on x86).
* **LSE → native atomics**: `cas*/casp*`,
  `ldadd/ldclr/ldeor/ldset/ldsmax/ldsmin/ldumax/ldumin/swp` (all A/L variants, 8–64 bits) →
  `__atomic_*` seq_cst (= x86 `lock`); `ldar/stlr/ldapr/ldapur` → atomic load/store;
  `ldxr/stxr/ldxp/stxp` emulated by CAS.
* **PAC → nop/ret**: `pacibsp/autibsp/xpaclri…` (HINT space) and the register forms
  `PAC*/AUT*/XPAC*` are nops; `retab/retaa` = `ret`, `braa/blraa…` = `br/blr`. (Unicorn has PAC
  disabled in SCTLR_EL1, hence the same semantics.)
* **FP**: ARM semantics reproduced (see `runtime/simd.h`): NaN (SNaN priority, 1st operand,
  positive default NaN, FPCR.DN), FMIN/FMAX/NM with signed zeros, saturating conversions, fused
  `fmadd/fmla`, `-ffp-contract=off` so that `fmul`+`fadd` are never fused, FRECPE/FRSQRTE using
  the tables from the ARM pseudocode, FPCR.RMode/FZ → MXCSR.
* **TLS**: `mrs tpidr_el0/tpidrro_el0` read the state; `dc zva` zeroes 64 bytes.

Example of emitted code (rtld):

```cpp
void f_7100000000(CPUState* ctx) {
L_710000000c:
    TRACE(0x710000000cull); /* cmp x0, #0 */
    { (void)(subs64(ctx, ctx->x[0], 0x0ull)); }
    TRACE(0x7100000010ull); /* b.ne #0x7100000090 */
    if (!ctx->zf) goto L_7100000090;
    ...
    ctx->x[30] = 0x7100000034ull; PUSH_RET(0x7100000034ull); f_71000021e0(ctx);
```

## Differential validation test bench

The DLL of the recompiled code (compiled with `RECOMP_BENCH RECOMP_TRACE RECOMP_CHECK_RET`) is
loaded through ctypes into the Python process, which allocates the guest memory **at the same
addresses** (`VirtualAlloc` at a fixed address). Unicorn (`max` CPU: LSE, RCpc…) runs the
original ARM code on an identical copy.

* `func`: for each function and each trial, an identical random initial state on both sides
  (arguments pointing to a work area filled with pointers/values, stack, TLS, V registers with
  special FP values). Both sides record the complete state (X0–X30, SP, NZCV, V0–V31) **before
  each instruction**; the traces are compared step by step, then the final state and the memory
  (`.data/.bss`, stack, work area, TLS). The first divergence points to the faulty instruction.
  The imports point to thunks (which return 0), `svc` returns 0, on both sides. Verdicts: `PASS`
  (identical, including a fault/trap at the same step), `FAIL`, `NONCODE` (call through a random
  pointer into data: not comparable), `NOTBUILT` (target outside the compiled batch), `UNIMPL`.
* `fuzz`: each distinct instruction word is translated in isolation and executed on N random
  states (base register of the memory accesses pointed at the work area, sometimes unaligned);
  comparison of the registers + a memory window. `--mutate OLD=NEW` deliberately corrupts the
  translation to **check that the test bench detects errors** (done: every mutation tested —
  flags, shifts, access sizes, FP operations, lanes — produces failures).
* Known bug in the reference: Unicorn 2.1.4 (QEMU 5) compares 8/16/32-bit `ldsmax/ldsmin` as
  **unsigned**. These cases are checked by an independent Python oracle and classified `REFBUG`
  (our translation follows the ARM ARM).

## Results (2026-11-08)

See `bench/results/validation_phase1.log` for the last full run (the quick suite `--quick`,
rerun after Phase 2, gives the same results: `bench/results/validation.log`).

Figures from the last full run of `bench/run_all.py` (final code):

| Test | Result |
|---|---|
| Decoder on **all of main** | 49,811,607 instructions, **0 unhandled** |
| rtld, whole functions | 43 functions × 16 trials, 383,999 instructions compared step by step: **670 PASS, 0 FAIL** (18 NONCODE); coverage 41% (47.7% on another random draw) |
| subsdk3, whole functions | 151 functions × 16 trials, 38,139 instructions step by step: **2,416/2,416 PASS**; coverage 38% |
| rtld / subsdk3, fuzzing | 1,174 + 1,434 words × 16 trials = 41,728 executions: **0 failures** |
| main, FP/NEON fuzzing | 30,702 distinct words × 8 trials = 245,616 executions: **0 failures** |
| main, integer fuzzing | 40,000 words × 6 = 240,000 executions: **0 failures** |
| main, rare families (LSE, structure ld/st, tbl, estimates…) | 25,000 words × 8 = 200,000: 199,993 PASS + 7 REFBUG (Unicorn bug confirmed by oracle), **0 failures** |
| main, saturating (sqdmulh/sqrdmulh/sqshl) | 12 words × 32: 384/384 |
| main, whole functions | 600 functions (closures ≤ 60) × 8 trials, 624,047 instructions step by step: **4,670 PASS, 0 FAIL** (88 NONCODE, 42 NOTBUILT) |
| main, first compiled batches | batch 1: 3,000 functions / 167k instructions → -O2 in 19–23 s; batch 2: 20,000 functions / 1.29M instructions, 112 MB of C++ → -O2 in 41 s (16 threads), 23 MB of objects |

Bugs found and fixed thanks to the test bench during Phase 1: fall-through at the end of a
function onto a padding `udf` after a no-return call; quadratic splitting of the FDE-less PLT
stubs; LLVM jump tables whose base is hoisted out of the loop (rtld); test bench artifacts
(Unicorn data abort ≡ access violation; data imports pointing into the thunk area).

Extrapolation to the whole of main: ~4.3 GB of C++ (without comments), ~25 min of -O2
compilation on 16 threads, ~0.9 GB of objects.

## Phase 2 — native executable (2026-11-08)

### Build and run

```bash
python fullbuild.py sdk subsdk0 subsdk1 subsdk2 subsdk3 main -j 15   # ≈ 33 min (main ≈ 30 min)
python link.py                                                          # ≈ 10 s → build/full/recomp_main.exe
build/full/recomp_main.exe [-v 0|1|2] [--log file]                      # log: recomp_run.log
```

`fullbuild.py` discovers the functions in parallel (rounds until a fixed point is reached),
splits them into batches of about 60,000 instructions, generates each batch without `TRACE`
lines, compiles it at -O2 and then **deletes the source**: main = 251,466 functions, 51.3M
instructions, 3.1 GB of C++ never present on disk all at once, 0.85 GB of objects.
Content-based cache: rerunning after a change to the runtime recompiles nothing. `link.py`
produces an 890 MB executable (`--modules sdk,...` to link without main during a build).

### Architecture choice: recompiled SDK, emulated kernel

Instead of rewriting by hand the 998 functions that main imports from the SDK, **the SDK is
recompiled like everything else** (2.2M instructions) and what lies beneath it is emulated:

* **the Horizon kernel at the `svc` level**: the SDK contains only 57 `svc`s, each in a small
  wrapper (standard ABI, verified on the wrappers);
* **the system services at the IPC level** (HIPC/CMIF/TIPC), with stubs that log every unknown
  command: the log draws up the list of what remains to be done.

The libc, libc++, `nn::os`, client-side `nn::fs`, the allocator, TLS (the SDK writes
`tpidr_el0` itself)… therefore work as is. An API-level HLE replacement remains possible
function by function: a native function registered in the dispatch after the modules replaces
the recompiled code (calls via PLT/pointers).

### What the executable does

1. Reserves the guest space `[0x70_0000_0000, 0x80_0000_0000)` (identity guest == host), linked
   with `--disable-high-entropy-va` so that Windows places nothing there.
2. Loads the modules (`manifest.txt`), applies RELA/JMPREL/RELR (main: 94,052 relative +
   2,763 symbolic, all resolved), with rtld's global scope (main first: its `malloc` replaces
   the SDK's).
3. Reproduces rtld: `nn::init::Start(main thread handle, base of main, f2, f3, f4)` with three
   native callbacks; `f3` runs the `_init` functions in the order **sdk → subsdk3 → … → main**
   (rtld inserts each module at the head of the list); fills in the rtld variable that `nn::ro`
   uses.
4. Guest main thread in a host thread with a 256 MB stack (guest stack 1 MB, priority 44,
   according to `main.npdm`).

Emulated kernel (`runtime/os/kernel.cpp`): threads (one host thread per guest thread),
`ArbitrateLock/Unlock` mutexes, `WaitProcessWideKeyAtomic/SignalProcessWideKey` condvars,
`WaitForAddress/SignalToAddress` address arbiter (3 signal modes, like mesosphère), events,
multi-object `WaitSynchronization` with cancellation, heap (`SetHeapSize`), `MapMemory` (by
moving: the source becomes inaccessible, as on the console), alias-region physical memory,
shared memory, `QueryMemory` on a real region map, `GetInfo`.

Crashes: **guest** call stack reconstructed by unwinding the host stack and mapping each host
address to its recompiled function, with the SDK symbols demangled.

### Result: how far the game boots

The game gets through the whole SDK initialization and its own constructors, enters `nnMain`,
mounts its romfs and writes to its log:

```
[lm] vfs.nintendo.cpp(79): note: fs: MountRom succeeded.
[lm] ==[ CPU:Switch 2 (2), RAM:8192MB (2), OS:0 (new), GPU:Switch 2 (2), VRAM:0MB (2), Driver:recommended, Gen:2 ]==
[lm] vgpu.impl.c(229): note: game-0-gpu: Choosing default backend nvn (3)
```

It then starts ~8 worker threads, runs for 1.4 s, then stops (reproducibly, 6 runs out of 6) in
`nn::gs::sdk::BootGraphicsSystem` → `nn::gsv::BootWithRemoteMemory`: the startup of the
Switch 2 graphics system, which expects a handle from `ISelfController` (command 2000,
unknown). **This is the boundary of the graphics phase.**

Steps passed, in order: `nnosInitialize`, `nninitInitializeSdkModule` (applets, aoc, pctl),
`nntimeStartup`, `nninitStartup` of main (heap + VAMM), constructors of all the modules
(including the C++ exception avoided by fixing `clock_gettime`), `nnMain` → romfs mount,
sockets, nifm, `nn::ro`, accounts, then graphics.

### Facts discovered (Switch 2 kernel / services)

* `GetInfo`: new identifiers. **29/30** = 3rd region address/size pair (after heap and alias,
  for an `AddressSpaceAllocator`); **31** = read by `GetRemoteMemoryUsage` (0); **33** = page
  size (0x1000; `ProtectRelro` checks alignment against it, the VAMM maps its 1st management
  page with it); **32** unknown (0). **16** (system resource size) ≠ 0 enables the VAMM
  (`nn::os::AllocateAddressRegion`), which main cannot do without.
* Time shared memory: new block at 0xD0 (continuous adjustment point, 2 × 0x38 bytes, non-zero
  source identifier), without which `clock_gettime(CLOCK_MONOTONIC)` returns EAGAIN and libc++
  throws an exception during the constructors of subsdk2.
* `appletOE`: `OpenApplicationProxy` is command 10. `bsd`: 36 = initialization (version
  0x1000b), then Switch 1 numbering (corrected in Phase 3: 1 = `StartMonitoring`,
  2 = `Socket`); the engine requires that a socket can be created, even offline.
* subsdk2 (DLSS) uses a TLS descriptor (`R_AARCH64_TLSDESC`): wired to a native resolver that
  stops cleanly if it is called.

### HLE services written (`runtime/os/svc_*.cpp`)

| Service | Status |
|---|---|
| `sm:` | TIPC/CMIF: `GetServiceHandle` opens the HLE service or a logged stub |
| `appletOE` | `IApplicationProxy` and its sub-interfaces (common state + messages, controllers, application functions, preselected user, `IStorage`) |
| `lm` | SDK log and **game** log, decoded (text, function) |
| `time:*` | system/steady clocks, shared memory (including the 0xD0 block), time zone |
| `fsp-srv` | **virtual romfs** (RomFS header and tables built in memory, data read in place from the `.nup`, read-only); saves and SD card in host folders (`build/full/save`, `sdcard`) |
| `acc:*`, `nifm:*`, `pctl*`, `aoc:u` | single local user, network never connected |
| `bsd:*` | Switch 1 numbering (+ 36 = Switch 2 init), FreeBSD errno; real `eventfd`s, blocking `poll`, **TCP loopback** (bind/listen/connect/accept/send/recv: the engine's event loop uses it as a `socketpair`); any other destination is unreachable |
| `hid` | shared memory with a **Pro Controller connected as player 1** (see Phase 3), vibrations accepted |

## Phase 3 — graphics startup and render loop (2026-11-08)

### Running

```bash
python link.py                                   # after modifying the runtime (≈ 10-40 s)
build/full/recomp_main.exe                       # "recomp_main" window + recomp_run.log log
build/full/recomp_main.exe --dump 35             # + state of all the threads at 35 s
build/full/recomp_main.exe --trace-nvn           # every NVN call (native or stub) with the caller
build/full/recomp_main.exe --trace-api           # first main → SDK calls per thread
```

Modifying `hooks.txt` requires regenerating the affected module (`python fullbuild.py main -j 15`,
≈ 2.5 min incrementally thanks to the content-based cache).

### Result

The game gets past graphics startup, initializes NVN, opens the host window, loads
`bootstrap`, `global`, then the title screen (`title_screen_ftf`) and `prologue_cin`. Its
**render loop presents frames continuously** (≈ 42 fps, 90 s without a crash):

```
[gfx] nn::gs::sdk::BootGraphicsSystem(mémoire 0x0, 0x0) : court-circuité (NVN en HLE)
[nvn] nvnWindowInitialize : 3 textures 3840x2160 (format 56)
[gfx] fenêtre hôte 2560x1440
[lm ] game-0-render: Calling vrender_create
[nvn] image 1 présentée (texture 0/3, couleur 0.00 0.00 0.00)
[lm ] game-0-package: Loading …/environments/title_screen/title_screen_ftf.level.package_list
[hid] manette Pro émulée connectée (joueur 1)
[gfx] 42.4 img/s (image 853)
```

**The content of the frames is not rendered yet**: the NVN commands (draws, compute dispatches,
shaders) are accepted then ignored, and the window displays the last clear color of the
presented texture, with the frame counter. That is Phase 4 (translation of the rendering).

### Architecture

* **`nn::gs` / `nn::gsv`** (startup of the Switch 2 graphics system: remote memory, nvsrv,
  syncpoints): `BootGraphicsSystem` and `CheckGraphicsSystemInitialized` become no-ops, the
  `NativeSync` waits succeed immediately.
* **`nn::vi`**: a fake display, layer and native window (1080p, 60 Hz, SDR).
* **NVN in HLE**: the game obtains all of NVN through
  `nvnBootstrapLoader("nvnDeviceGetProcAddress")` then 728 names (`nvnLoadCProcs`). We return
  **native addresses**: 124 implemented functions (device, queue, sync, pools, buffers,
  textures, window, command buffers, presentation) and, for the others, named stubs drawn from a
  reserve of 1024, which log their first call and return 0. GPU address = CPU address; the syncs
  are always signaled.
* **NVN object identity**: the engine **copies** initialized NVN objects (opaque structures
  whose state lives in their memory on the console). At initialization, we therefore write into
  their first 8 bytes an identifier (`NVH1` | id) that follows the copies; the host state is
  indexed by this identifier.
* **Fibers and coroutines**: the `nn::os` fibers and the engine's assembly coroutines
  (`main+0xba33c30`, saving the callee-saved registers then swapping stacks) are implemented
  with Windows fibers, each with its own `CPUState`. `hooks.txt` routes the direct calls to
  these functions through the dispatch, where the native ones replace them.
* **Audio**: `nn::audio` streams consumed at 48 kHz by a clock (events signaled), hardware Opus
  decoder → silence (960 samples per packet). Since 2026-11-09, the sound is output through the
  sound card (see "Sound").
* **Input**: the hid shared memory presents a Pro Controller (FullKey style) connected as
  player 1, fed at 60 Hz by `input.cpp` (keyboard when the window has focus, first XInput
  controller):

  | Switch control | Keyboard (by position, QWERTY / AZERTY) | XInput controller |
  |---|---|---|
  | left / right stick | W A S D (Z Q S D) / I J K L | sticks |
  | D-pad | arrow keys | D-pad |
  | A / B / X / Y | C or Enter / X or Backspace / V / Z (W) | B / A / Y / X (by position) |
  | L / R / ZL / ZR | Q (A) / E / R / T | LB / RB / LT / RT |
  | + / − | M (,) or Esc / N or Tab | Start / Back |
  | stick clicks | F / H | clicks |

* **Camera** (`nn::camera`, USB webcam): library initialized, no device plugged in
  (0x7c4 → "No camera device detected."). `nn::chat` (GameChat) is neutralized.

### Facts discovered (Switch 2, SDK 21)

* hid shared memory: Npad at 0x9A00 + i × 0x5000 as on Switch 1 (Handheld = entry 8,
  Other = 9), LIFO of 17 entries protected by a sequence number (odd while being written),
  sample numbers that must be consecutive, device type at +0x4188. **New**: `NpadCondition`
  block at 0x3E200 (last active Npad, hold type, initialized flag), read directly by
  `GetNpadJoyHoldType` (otherwise `ShowControllerSupport` aborts).
* IPC domains: cloned sessions (`CloneCurrentObject`) **share** the domain's object table (the
  fs client opens a file on one session and reads it on another).
* `nn::camera::Initialize` → 0xdc4 ("platform without a camera") leads to an engine path that
  dereferences a null pointer: this case never happens on the console. The safe path is "no
  device".
* Engine event loop (libuv-style): its cross-thread wakeup goes through a pair of TCP loopback
  sockets; without it, the loop crashes (empty callback list, -ECANCELED).

### Diagnostics

* `--trace-nvn`: every NVN call with its first 4 arguments, the symbolized caller and the
  thread. This is what revealed the copy of an `NVNbuffer` between `nvnBufferInitialize` and
  `nvnBufferMap`.
* Faulty guest instruction: the crash gives `function (hôte +offset)`. `nm` on the objects in
  `build/full/<module>/` gives the address of `f_<address>`; `objdump -d` around
  address + offset shows the host code; the `CPUState` offsets (`0x8*n` = `x[n]`,
  `0xf8` = `sp`) make it possible to recover the guest sequence.

## Phase 4 — Vulkan rendering (2026-11-08, in progress)

### Running

```bash
build/full/recomp_main.exe                       # Vulkan rendering if available (otherwise GDI presentation)
python shaders/shaderc.py -j 12                  # translates the dumped shaders → build/full/shader_cache
python link.py                                   # after modifying the runtime
```

| Variable | Effect |
|---|---|
| `RECOMP_RESOLUTION` | overrides `resolution` from `recomp.ini` (`720`, `1080`, `1440`, `2160`, `auto`) |
| `RECOMP_REFRESH` | overrides `refresh_rate` from `recomp.ini` (Hz) |
| `RECOMP_NATIVE_RES` | overrides `native_resolution` from `recomp.ini` (`0`: rendering at 50% like the console) |
| `RECOMP_CVARS="name=value;…"` | engine variables appended to `veclipse_build.cvar` |
| `RECOMP_FRAMES_IN_FLIGHT` | frames waiting to be displayed before acquisition blocks (2 by default) |
| `RECOMP_NO_VSYNC_EMU=1` | no back-pressure at the virtual vblank (free-running frame rate) |
| `RECOMP_FH_MODE=9` | empty `ListFrameHistory` (the engine's regulator runs open-loop) |
| `RECOMP_PERF=1` | per-frame timings: presentation, GPU thread, operations, `draw` steps, sync waits |
| `RECOMP_FRAME_TRACE=N`, `RECOMP_FRAME_TRACE_MS=x` | system calls longer than x ms (1 by default) in frames N to N+2 |
| `RECOMP_TS_LOG=N` | GPU timestamps written and read back by the game (frames N to N+3) |
| `RECOMP_AUTOPRESS=1` | presses A for 100 ms every 2 s (title screen) |
| `RECOMP_RECORD_DIR=folder` | MP4 clips of the cutscenes for the launcher (`record.cpp`): detected by their black bars, cropped without them; `RECOMP_RECORD_CLIPS` (6), `RECOMP_RECORD_SECONDS` (9), `RECOMP_RECORD_MIN` (4), `RECOMP_RECORD_GAP` (12), `RECOMP_RECORD_AFTER` (frame), `RECOMP_RECORD_EXIT=1` (quit after the last one) |
| `RECOMP_DUMP_SHADERS=1` | dumps all of the game's shaders into `build/full/shaders/` (input of `shaderc.py`). Without this variable, only unknown shaders (neither translated nor already dumped) are written, with a "shader inconnu" line in the log |
| `RECOMP_NO_SHADER_DUMP=1` | writes no shader at all, not even an unknown one |
| `RECOMP_SAVE_DIR=folder` | game save stored in this folder instead of `build/full/save/`: to be used for all automated tests, so that the player's save is left untouched |
| `RECOMP_SNAPSHOT=N,M` | PNG of presented frame N, M (cropped area, half size) |
| `RECOMP_FRAME_STATS=N` | log of frame N: commands, programs, bindings, targets |
| `RECOMP_VK_DEBUG=N` | Vulkan log of frame N: handle → texture object → Vulkan image, addresses |
| `RECOMP_NO_VULKAN=1` | disables Vulkan |
| `RECOMP_PEEK=addr[:n],…` | with `--dump`: contents of guest memory |
| `RECOMP_TEX_LOG=1` | log of every `nvnTextureInitialize`: size, format, swizzle, packaged layout |
| `RECOMP_TEX_DUMP=N` | at frame N, raw memory of the packaged textures into `build/full/tex_dump/` (decoding: `shaders/texview.py`) |
| `RECOMP_NO_TEX_UPLOAD=1` | does not upload the game's textures (neutral gray, the earlier behavior) |
| `RECOMP_RT_SNAPSHOT=N` | at frame N, PNG of each render target (color, and depth as stretched grayscale) at the end of its pass (`build/full/rt_N_*.png`) |
| `RECOMP_FRAME_STATS=N+K` | log of frames N to N+K-1 |
| `RECOMP_DRAW_DUMP=N:k` | dumps the k-th indexed draw of frame N into `build/full/drawdump/` (constants, vertices, indices, state) and reads these buffers back through the GPU (`*.gpu.bin` / `*.cpu.bin`) |
| `RECOMP_GPU_DIAG=1` | NVIDIA markers (`VK_NV_device_diagnostic_checkpoints`) before/after each draw and compute dispatch, `VK_EXT_device_fault` report: on a hang, identifies the draw in progress |
| `RECOMP_GPU_SERIAL=1` | each draw completes before the next one (same batch): with `RECOMP_GPU_DIAG`, identifies exactly the faulty draw |
| `RECOMP_SYNC_FROM=N` | from frame N onward, each draw / compute dispatch is submitted and waited for on its own |
| `RECOMP_FLUSH_SUBMIT=1` | the GPU executes each of the game's submissions before it returns |
| `RECOMP_DRAW_WATCH=hash` | bindings (separate textures → image, targets, state) of this shader's draws, at every change |
| `RECOMP_DBG_SSBO=1` | with `RECOMP_DRAW_WATCH`: writable buffer in set 1, binding 31, for a hand-modified shader (register values read back after each frame) |
| `RECOMP_TEX_SLOT_WATCH=id`, `RECOMP_SAMP_WATCH=id` | rewrites of a slot of the texture / sampler set, NVN parameters of the sampler |
| `RECOMP_POOL_AUDIT=N` | every N frames, samples of each imported pool read back through the GPU and compared with the CPU; working set, Vulkan memory budget |
| `RECOMP_POOL_LOG=1`, `RECOMP_MEM_LOG=1` | creation / destruction of NVN pools; memory-mapping system calls |
| `RECOMP_NO_COMPARE`, `RECOMP_NO_BORDER`, `RECOMP_NO_3D_TEX`, `RECOMP_NO_ATT_BARRIER`, `RECOMP_NO_DEPTH_BIAS`, `RECOMP_NO_CULL` | disable one feature for a diagnosis (sampler comparison, border mode, 3D views, end-of-pass barriers, depth bias, face culling) |
| `RECOMP_VIEWPORT_VK=1` | old viewport convention (positive height): the scene is stored upside down |
| `RECOMP_FLIP_FRONT=1` | reverses the front-face winding |
| `RECOMP_DEPTH_EQUAL_AS=f` | replaces the EQUAL depth test with NVN function f (7 = GEQUAL, 8 = ALWAYS) |
| `RECOMP_NO_DEPTH_ONLY=1` | skips draws with no fragment shader (depth mask of the interface) |
| `RECOMP_NO_COPY_TEX=w` | skips `CopyBufferToTexture` calls to textures of width w (0: all of them) |
| `RECOMP_SKIP_COPY_TEX_1X1=1` | skips copies to 1×1 textures (old workaround for limitation 28, now resolved) |
| `RECOMP_FINISH_NO_FLUSH=1` | `nvnQueueFinish` without submitting the recorded Vulkan work (former cause of the blocky text) |
| `RECOMP_COPY_IN_PLACE=1` | `CopyBufferToTexture` reads the source at GPU execution time instead of a snapshot taken at recording time |
| `RECOMP_CPU_BUFFER_COPY=1` | `CopyBufferToBuffer` done by the CPU at recording time (old behavior) instead of an ordered GPU copy |
| `RECOMP_GPU_PROFILE=N` | at frame N, GPU duration of each draw and compute dispatch (timestamps), summed per program: the 30 most expensive go to the log |
| `RECOMP_SYNC_SUBMIT=1` | synchronous submissions: the GPU thread waits for each submission to finish (before the 8th pass) |
| `RECOMP_SNAPSHOT_EVERY=n`, `RECOMP_SNAPSHOT_DIR=d` | one snapshot every n frames; (existing) folder for the snapshots |
| `RECOMP_VOLUME=0..100` | output volume (100 by default; 0: muted, the sound card still paces the game's audio) |
| `RECOMP_NO_AUDIO=1` | no audio output: streams consumed by the virtual clock (the earlier behavior) |
| `RECOMP_AUDIO_WAV=f.wav` | records the game's mix (48 kHz, stereo, float, before the volume) |
| `RECOMP_AUDIO_LOG=1` | every 10 s: frames written, frames played, underruns and peak of each stream; Opus decoders and packets |
| `RECOMP_COPY_LOG=1` | bytes copied to small textures (≤ 64 bytes) |
| `RECOMP_NO_TEX_VIEW=1` | ignores the texture pool's views (swizzle, levels, layers) |
| `RECOMP_SAMP_LOG=1` | NVN parameters of every sampler created (filters, wrap, comparison, LOD) |
| `RECOMP_OLD_FILTERS=1` | old filter table (1-based, linear and nearest swapped): diagnostic |
| `RECOMP_DISPATCH_LOG=1` | each compute program executed (once) and the layout of its bank 0 |
| `RECOMP_NO_GLOBAL_MEM=1` | skips compute dispatches that use global memory (`LDG`/`STG`/atomics) |
| `RECOMP_NO_TEX_COPY=1` | skips `CopyTextureToTexture` (old behavior: stale shadow atlas) |
| `RECOMP_WINDOW` | overrides `window_mode` from `recomp.ini` (`borderless`, `windowed`) |
| `RECOMP_SKIP=pattern1,pattern2` | skips draws and compute dispatches whose program label contains a pattern, or one of whose shaders has this hash (e.g. `ssao`, `volumetric_fog`). Under Git Bash, a pattern that starts with `/` is converted to a Windows path and no longer matches anything |
| `RECOMP_KEY_SCRIPT="38:A,43:-A"` | scripted presses: button (A B X Y L R ZL ZR PLUS MINUS LEFT UP RIGHT DOWN LSTICK RSTICK) pressed, or released with `-`, at the given time in seconds. Holding A for 5 s skips a cutscene; "38:A,43:-A,52:A,57:-A" usually leads to the training in 70 s (depending on loading times) |
| `RECOMP_BACKGROUND_INPUT=1` | reads the XInput controller even when the window does not have focus (old behavior) |
| `RECOMP_INPUT_LOG=1` | log of every button change and of every change in the presence of the XInput controller |
| `RECOMP_CNTFRQ=hz` | frequency of the guest counter (31,250,000 by default, that of the Switch 2) |
| `RECOMP_ALIAS_PACKAGED=1` | old reuse, by address, of a packaged image without comparing its contents (stale textures) |
| `SHADERC_NO_CLIP=1` | (`shaderc.py`) translates without `gl_ClipDistance` |

Validation layer (MSYS2 package, already present):
`VK_LAYER_PATH='C:\msys64\ucrt64\bin' VK_INSTANCE_LAYERS=VK_LAYER_KHRONOS_validation`; the only
remaining error: `Input-08733` (limitation 23). With bindless arrays, the game drops to
1-5 fps under validation.

### Result

Every frame of the game is executed on the GPU (RTX 5070 Ti, Vulkan 1.4), at ≈ 48-50 fps:
960×540 G-buffer, SSAO, FXAA, TAA, upsampling to 1920×1080, final grading through a
**64³ 3D LUT computed at startup by compute shaders** (`scene_lut_generation`,
`display_lut_generation`, `env_brdf`), then presentation of the cropped 1920×1080 area of the
3840×2160 window texture. The displayed image is a uniform color: **the scene does not contain
any geometry yet**, because the game stays on the title screen (loading of `prologue_cin` stuck
in the Wwise audio engine, limitation 14).

Milestones reached:

1. **1×1 resolution → 1920×1080**: the engine reads the screen size from `DisplayInfo` (+0x50 /
   +0x58, max layer width/height) returned by `nn::vi::ListDisplays`, which the HLE left at
   zero; `QueryDisplayBufferMaxResolution` returned 1920 instead of an enumeration (0..3).
2. **Vulkan images shared by address**: the engine often describes the same memory with
   several texture objects (render target, then pool texture); they share one image.
3. **Initialization outside the render pass**: transitions and fills were emitted inside a
   dynamic rendering pass (validation error); bindings are done before the pass.
4. **Compute shaders**: decoding of `SUST`/`SULD` with a handle in a constant bank (`0xb9b`…),
   translation to format-less `imageStore`/`imageLoad` (`GL_EXT_shader_image_load_formatted`),
   bindless storage images, `vkr::dispatch`, `BindImages`.
5. **Window crop** (`nvnWindowSetCrop`) applied to presentation and to snapshots.

### Architecture

* `shaders/`: `nvshader.py` (control section 0xE0 bytes + SPH v4 header 0x80 bytes), `sass.py`
  (SM 8.x decoder, 128 bits), `glsl.py` (SASS → GLSL: `switch (pc)` loop, `uint` registers,
  constant banks as std430 SSBOs), `shaderc.py` (batches → SPIR-V through the MSYS2
  glslangValidator, + `.meta` read by the runtime). **55/60 graphics stages and 9/170 compute
  stages** translated (the other compute shaders read global memory: `LDG`/`STG`).
* `runtime/os/nvn_cmd.cpp`: recording of command buffers (operation list),
  NVN state objects, programs, texture/sampler pools, handles.
  `nvn_exec.cpp`: execution at submission (states, counters, buffer → buffer copies,
  engine calls). `vk_render.cpp`: Vulkan engine.
* Engine: imported NVN pools (`VK_EXT_external_memory_host`, vertex, index and
  uniform buffers read in place), one Vulkan image per texture object (shared by address),
  dynamic rendering, cached pipelines (hash of the states), bindless descriptors indexed by
  the NVN pool identifier (set 2: textures 0-6, samplers 8, storage images
  10-15), constant banks as SSBOs (sets 0/1), driver constants generated in a ring,
  presentation by blit onto a FIFO swapchain.

### Facts discovered (NVN2 / Switch 2)

* `nn::vi::DisplayInfo` = 0x60 bytes: name[0x40], bool, i64 layer count, i64 width, i64 height.
  `BufferMaxResolution`: 0 720p, 1 1080p, 2 1440p, 3 2160p (engine table).
* Graphics: UBO of slot k → bank **k+3** (as in compute; k+2, adopted at first, read the
  matrices from the wrong buffer); bank 1 = program constants (`BRX` jump tables);
  bank 2 = handles (see "The cutscene is displayed"); bank 0x18 = driver constants
  (1/target size, size, viewport as integers).
* Compute: bank 0 = driver (image handles starting at 0x10, or 0x20 if a UBO is read),
  UBO of slot 0 → bank 3 (verified on 3 shaders).
* Images and textures share the pool's identifier space (`RegisterImage`). `SUST`/`SULD`:
  dimension 0 1D, 2 1D array, 3 2D, 4 2D array, 5 3D.
* The game fills 821 textures directly in memory (data already in GPU format) and uses
  only 11 `CopyBufferToTexture` calls.

### Beyond the title screen (2026-11-08, 4th pass)

**The "Wwise deadlock" was a lost wakeup in the emulated kernel.** The SDK's `nn::os` tests the
condition variable's word in user mode: `InternalConditionVariableImplByHorizon::Signal()` /
`Broadcast()` do not make the `SignalProcessWideKey` system call if it is 0. Our
`WaitProcessWideKeyAtomic` released the mutex **and then** wrote 1 to that word: a thread that took
the mutex between the two signaled into the void and the waiter slept forever. The Horizon kernel
writes the word before releasing the mutex (`KConditionVariable::Wait`); `kernel.cpp` now does the
same. Decisive clue: at the hang, the event awaited by `AK::AudioMgr` (`main+0xf0f3ca0`) had
its "signaled" flag set to 1 while the thread was still asleep on its condvar. The other forms of the
hang (`AK::BankMgr` waiting for a read by the `AK::IOThread` thread to finish) had the same
cause. Result: 12 launches out of 12 get past the title screen (prologue at ≈ 8.5 s, loading of the
`map_tutorial` tutorial at ≈ 31 s, then of the `corneria_briefing` opening cutscene), at 60 fps.
The rare hang at startup (limitation 16) has not appeared since.

**Packaged textures**: uploaded on first use (`upload_packaged`, `vk_render.cpp`). All of the
game's packaged formats are BCn (BC1, BC3, BC4, BC7) or uncompressed: no ASTC. The
layout was established from the data (raw dump, search for the permutation that gives
the smoothest image, then visual verification of 11 textures and their mips):

* GOBs of 64 bytes × 8 rows; the 16-byte unit (bytes `x[0..3]` of a row) is ordered by
  `y0` (bit 4), `y1` (bit 5), `x4` (bit 6), `y2` (bit 7), `x5` (bit 8) — **not** the Maxwell order
  (`y0, x4, y1, y2, x5`);
* blocks `bh` GOBs high, in columns one GOB wide; `bh` of a level =
  min(2^L, smallest power of 2 of GOBs covering the level, 16 at most), where L is the first
  byte of `NVNpackagedTextureLayout` (4 in general, 0 for non-power-of-2 sizes);
* mip levels one after another (width aligned to 64 bytes, height to 8·bh rows).

`nvnTextureBuilderSetPackagedTextureLayout`, `SetStride`, `SetSwizzle` (applied to views:
`RGB1`, `RRR1` for BC4) are implemented.

**Shader translator** (131/317 stages, up from 120): 8/16-bit `F2I` and f16 source; `BREAK`
(no effect per thread, like `BSSY`/`BSYNC`); shadow lookups `TEX.DC` / `TLD4.DC`
(`sampler*Shadow`, comparison samplers on the Vulkan side); `TXD` (`textureGrad`, operands:
coordinates then layer, interleaved derivatives); `HSETP2`; `BRX` (indirect jump: target = address
read from **bank 1**, jump table). A program's bank 1 = the constants placed after its
code (`code + ctl[0x40]` to `code + ctl[0x44]`): `RECOMP_DUMP_SHADERS` dumps it (`.cb1`) and the
translator embeds it as a constant array. Dumps are named by hash (`h<hash>_<i>`).
Forms `0xf60` / `0xf6c` (TEX / TXD, bit 91): provisionally decoded as `0xb60` / `0xb6c`.

**Image**: the cutscene runs (1024² shadow cascades, 8192² shadow atlas, main pass
2560×1440 R11G11B10F + RG16 + D32S8, SSAO and volumetric fog in compute), ≈ 680
draws per frame, ≈ 70 of them skipped, but the image stays empty: the main material
(`main.shader_graph[standard]`) is not translated yet (limitation 22).

### The cutscene is displayed (2026-11-09, 5th pass)

**Handles and banks (established from the shaders' reads and the game's bindings).**

* UBO of slot k → bank k+3 in graphics as in compute. This is the fix that made
  the first real geometry appear (the space scene of the title screen). It was verified by
  recomputing a vertex shader on the CPU (`vsemu.py`) with the buffers dumped by
  `RECOMP_DRAW_DUMP`.
* Bank 2 (0x660 bytes, built for each draw):

  | Offset | Contents | NVN binding |
  |---|---|---|
  | `0x20 + 8k` | 32 combined handles | `BindTextures` |
  | `0x120 + 8k` | 8 images | `BindImages` |
  | `0x168 + 8k` | 128 separate textures (0x160 before the 6th pass: wrong) | `BindSeparateTextures` |
  | `0x568 + 8k` | 32 separate samplers (0x560 before: wrong) | `BindSeparateSamplers` |

  Handle = texture identifier (20 bits) | sampler identifier << 20.
  `nvnDeviceGetSeparateSamplerHandle` therefore returns `id << 20`, and the shaders combine the two
  handles with an OR before a bindless `TEX` (`0x361`, handle as the last operand).
* Forms `0xf60` / `0xf6c` (bit 91): handle in a **pair of uniform registers**
  `URn` (texture | sampler << 20) / `URn+1` (sampler), n = bits 40-45. Fixed in
  the 6th pass (see below): it was not an index of a bound texture.
* `FMUL`: `pdiv` field = scaling by 2^(pdiv−4) (4 = ×1).
* Depth: infinite projection with reversed Z and a top-left origin. The game never calls
  `SetDepthMode`, hence the default [0, 1] range.

**The "black" cutscene was a lost GPU.** Around 38 s (frames 1,800 to 2,080 depending on the
timing), a command batch never completed. Windows reset the GPU after 2 s
(TDR) and the Vulkan device was lost, silently. All the following frames were black
and the readbacks zero: shadow maps "without depth", imported pools read as zero by the
GPU. The diagnostic chain:

1. GPU readback of the dumped draw's buffers: everything is zero;
2. periodic check of the pools: the break is dated, right after 2 s without a response;
3. return codes: `VK_ERROR_DEVICE_LOST`;
4. NVIDIA markers and serialized mode: the faulty draw is a 36-index cube of the material
   `main.frag.glsl` (vertex `ea1055854ca01c0b`, fragment `00f1ea3b370dd924`) in the main
   pass;
5. neutralization of its texture reads by bisection, then measurements inside the shader
   itself (`RECOMP_DBG_SSBO` buffer).

Fixes, all kept:

* **`CALL.REL.NOINC`** (bit 86 of `0x944`) is a jump, not a call. This is the case for the 95 dumped
  `CALL`s: this is how the compiler exits divergent loops (`@P CALL.NOINC exit ; BRA head`)
  and calls subroutines whose return address is in a register. Pushing them onto the stack
  overflowed `cstack[8]` in nested loops. **`RET.REL.NODEC Ra`** = indirect
  jump to `Ra` (address stored by `MOV` before the call).
* **Dummy descriptors**: the 12 bindless arrays (16,384 slots each) and the
  4,096 samplers first receive a black 1×1 image of the right type and a default
  sampler. A slot that was never written and then read made the GPU read address 0.
* **Non-uniform combinations**: `nonuniformEXT(sampler…(T[…], SMP[…]))`, because the result
  of `OpSampledImage` must itself be `NonUniform`. Identifiers are clamped to 16,383.
* **`robustBufferAccess2` / `robustImageAccess2`**: an out-of-range read from a bank returns
  0, like `LDC` on the hardware, and not the contents that follow in the imported pool.
* Image barrier (GENERAL → GENERAL) on each target at the end of a render pass.
* **Safeguard in the dispatcher of shaders with loops**: beyond one million block
  transitions, the invocation stops. With this addition alone, the faulty shader no longer hangs
  the GPU. The safeguard has never triggered, and no infinite loop was measured: any
  modification of the shader was enough to make the failure disappear, and the exact cause in the
  driver remains unknown (limitation 24).

Result: two complete runs (75 s) without losing the device, at 60 fps. The
opening cutscene is displayed: scenery, characters, lighting and shadows. The shadow
cascades of frame 2401 now contain real depths (up to 0.30, versus 0
before). Visible defects: "woven" patterns on many surfaces, a blue sphere,
overexposure (auto-exposure is computed by compute shaders that are not yet
translated), see limitation 25. Translator: 153 stages out of 317 (graphics 139/144).

### Rendering fixed (2026-11-09, 6th pass)

Starting point: the "hideous" cutscene (upside-down image, woven patterns, black room).
Each cause was isolated on the pass captures (`RECOMP_RT_SNAPSHOT=N+K`) and the frame log.
Ten fixes, all established from the game's data:

1. **Orientation (viewport)**. NVN follows `glClipControl`: with an upper-left origin, normalized Y +1
   goes to the top row of the image, as in D3D, whereas Vulkan puts −1 there. With a positive
   viewport height, the scene was stored upside down in memory. The full-screen passes that
   read their UVs from `gl_FragCoord` (distortion) kept it as is. Those that read them from a
   vertex attribute (motion blur, final scaling) flipped it. Fix: viewport `{x, y + h, w, −h}`
   with an upper-left origin. The holographic table is now in the foreground at the bottom, the
   Corneria hologram above it and the "Skip" prompt at the top right. Diagnostic:
   `RECOMP_VIEWPORT_VK=1` restores the old convention.
2. **Attribute interpolation (IPA), the cause of the "woven" patterns**. The hardware interpolates
   attribute/w in screen space. The shaders then multiply back by 1/`gl_FragCoord.w`, that is by w
   (verified on the main material and the motion blur). But the Vulkan "smooth" input is
   already perspective-corrected: the UVs of 3D objects ended up multiplied by their
   depth. The translator now reads the IMAP from the SPH header (2 bits per component, at
   0x18 + k):
   * perspective → `fin * gl_FragCoord.w`;
   * linear in screen space → `noperspective`;
   * constant → `flat`.

   Across the 317 dumped stages: 554 P components, 72 L, 5 C.
3. **Clears**. `ClearColor` and `ClearDepthStencil` went through `draw()`, which requires a
   graphics program. Right after a compute dispatch (volumetric fog, LUT, BRDF), they were
   skipped, and the targets kept the contents of the previous frames, which hid other
   defects. They no longer depend on the bound program.
4. **Depth-only draws** (`vui_depth_mask`, no fragment shader, color targets bound): they
   were skipped; they are now executed with a zero color write mask.
5. **The `0xf60` / `0xf6c` form of `TEX` / `TXD`**. Field 40-45 designates a pair of uniform
   registers, not a `BindTextures` slot. Just before it, the shader computes
   `UR4 = c[2][separate texture] | c[2][separate sampler]` then `UR5 = UR4 >> 20`. The
   proof: a shadow lookup, a 2D array and a 3D texture of the main material all used "4",
   that is 23 lookups on the same handle.
6. **Layout of bank 2**: separate textures at `0x168 + 8k`, samplers at `0x568 + 8k`. With
   these bases, every material lookup lands on a texture of the right type:
   * D16 8192² or D32F 8192×4096 shadow map for the comparisons;
   * 2D arrays, 3D volumes, 64×64 LTC tables;
   * fog volume (88×50, 3D) for the sky and the holographic surfaces;
   * bound samplers (ss10-12).

   With 0x160 / 0x560, the shadow comparison read a 32×32 3D texture and the sampler read
   an empty slot. This is the fix that lit the room again.
7. **Bank 0 of compute shaders**, read from the control section of each stage. The layout is
   as follows:
   * a 0x10-byte header;
   * 16 bytes per uniform buffer (count at byte 0xb1 of the control section);
   * 8 bytes per combined texture (byte 0xb3);
   * 8 bytes per image (byte 0xb6).

   The total size is word 0xb8, verified on the 10 translated compute shaders. Examples:
   * text SDF (2 buffers, no texture): image 0 at 0x30;
   * SSAO: t1 at 0x28, image 0 at 0x30;
   * fog integration: t0 at 0x20, image 1 at 0x30;
   * accumulation clear: images 5-7 at 0x48-0x58.

   The old heuristic ("images in offset order") wrote to images 0-2 instead of 5-7, and no
   texture handle was supplied to compute shaders. The translator now writes the
   `c0 nubo ntex nimg` and `texh bank:offset` lines into the metadata.
8. **`FSET` returns 1.0 / 0.0 (.BF)**, not a 0xffffffff mask. The 40 dumped `FSET`s have
   bit 72 at 0 (the bit taken for .BF until now) and are all used as floating-point operands. The
   mask, a NaN as a float, propagated through the whole fur lighting (`fur_vertex_color`): General
   Pepper's head was black. Found by instrumenting the shader: each invocation stores the
   first floating-point instruction that produces a NaN (`0x1a0 : fma(R15, R3, R0)`, R15 = `FSET`).
9. **`CopyBufferToTexture` and `ClearTexture` executed**. They were recorded and then ignored.
   * This is a Vulkan copy from the imported pool, in command order, with a region clamped
     to the level: a copy outside the image caused the GPU device to be lost.
   * The level, the layer and the key of the texture are frozen at recording time. The game reuses
     a single view object, which it modifies before each copy: when it was read at execution time,
     all the copies of the 512×512×128 BC7 array targeted its last level.
   * They fill the 64×64 LTC tables, the default textures and this array, which is streamed level
     by level.
   * Exception: the 1×1 textures (limitation 28).
10. **Texture pool views applied**. The view passed to `nvnTexturePoolRegisterTexture`
    (swizzle, level and layer range, depth / stencil mode) was ignored:
    every texture was sampled whole, with only its creation-time swizzle.

Also:
* invariant positions in vertex shaders (`invariant gl_Position`, `precise` registers,
  no FMUL + FADD fusion). The "standard" pass tests depth for equality
  against the pre-pass, which is drawn with a different vertex shader;
* `gl_FrontFacing` converted exactly (`uintBitsToFloat(cond ? ~0u : 0u)`), no more NaN
  constant.

Diagnostics added:
* every skipped draw or compute dispatch is logged once, with its cause and its program
  ("dessin ignoré (shader de calcul absent) : …");
* vertex buffers that cannot be found are logged;
* `RECOMP_DRAW_WATCH` prints the blend functions and the blend color;
* `RECOMP_DEPTH_EQUAL_AS`, `RECOMP_FLIP_FRONT`, `RECOMP_NO_DEPTH_ONLY`.

The magenta of the TAA target (format 42) is normal: the history is stored in YCoCg, and the game
clears it to (0.5, 0, 0.5).

Result: the cutscene is the right way up, textured, lit and shadowed, and the text is sharp. It
shows General Pepper (fur, cap, uniform, medals), the briefing room and the Corneria
hologram. Only one compute dispatch is still skipped per frame: `volumetric_fog_light`
(global memory). What remains: a gray haze in ellipses (limitation 25), black blocks in the
half-resolution depth-of-field blur pass (invisible in the final image), and a frame rate of 46 to
59 fps depending on the shot (limitation 27).

Diagnostic tool: `RECOMP_DRAW_WATCH=hash RECOMP_DBG_SSBO=1` and a hand-instrumented shader from the
cache. The ad hoc scripts add a line before the instruction at the given address and
recompile the `.spv`. The stored values are read from the `[dbg]` log, with a `.orig` copy
to put back in place afterwards.

### Settings: `recomp.ini` (interface with the future launcher)

`build/full/recomp.ini` is read at every launch and created with the default values if it is missing.
It is the intended point of contact between the launcher and the executable: the launcher writes this file
(or passes another one with `--config <file>`), then starts `recomp_main.exe`.

```ini
[display]
refresh_rate = 60          ; 60, 90 or 120 Hz (30 to 240 accepted, other values untested)
resolution = auto          ; auto (the host's primary display), 720, 1080, 1440, 2160 (or 4k)
native_resolution = true   ; false: rendered at 50% then upscaled, as on the console
window_mode = borderless   ; borderless (borderless full screen) or windowed

[game]
language = auto            ; auto (Windows language), fr, en-US, en-GB, de, es, es-419, it, nl, pt, pt-BR,
                           ; ja, ko, zh-Hans, zh-Hant: code returned to the game by nn::oe::GetDesiredLanguage
```

* The game language (added on 2026-11-09 at the user's request, also `RECOMP_LANGUAGE` and
  `--language`) is the one the game receives in place of the console's language. Verified: `en-US` puts the whole
  menu in English. According to the Nintendo store, the game includes Japanese, English, Spanish, French,
  Portuguese, German, Italian, Dutch, Korean, Simplified and Traditional Chinese; it picks the closest one.

* Increasing priority: default values < file < `RECOMP_REFRESH`,
  `RECOMP_RESOLUTION`, `RECOMP_NATIVE_RES` variables < `--refresh`, `--resolution`, `--native-res` options.
* Booleans: `true/false`, `1/0`, `yes/no`, `on/off`, `oui/non`. Sections and comments
  (`;`, `#`) are ignored; a UTF-8 BOM is accepted.
* An invalid value or an unknown key is reported in the log (`[cfg]`) and ignored; the
  log summarizes the settings in effect and where they come from:
  `réglages : 90 Hz [recomp.ini], résolution 1080 [recomp.ini], rendu interne 50 % [recomp.ini]`.
* A file passed with `--config` that does not exist is not created (default values).
* Code: `runtime/os/settings.h/.cpp`. The settings are read once: a change takes effect at the
  next launch.

### Performance, frame pacing and resolution (2026-11-08)

Result (title screen, RTX 5070 Ti, 2560×1440 host display at 165 Hz), average interval / worst case:

| Configuration | fps | ms per frame |
|---|---|---|
| default (1440p virtual display, native rendering, 60 Hz) | 60.0 | 16.67 / 17-19 |
| `RECOMP_RESOLUTION=1080` | 60.0 | 16.67 / 20 |
| `RECOMP_RESOLUTION=2160` (4K, 3840×2160 internal rendering) | 60.0 | 16.67 / 17.6 (60 s with no deviation) |
| `RECOMP_RESOLUTION=2160 RECOMP_REFRESH=90` | 90.0 | 11.11 / 11.9 |
| `RECOMP_RESOLUTION=2160 RECOMP_REFRESH=120` | 120.0 | 8.33 / 9.2 |

The real GPU costs only ≈ 0.4 ms per frame; the validation layer stays silent at 4K.

**120 Hz in-game (2026-11-09, 13th pass)**: on the title screen 120 fps holds, but not in a mission.
Test with `--refresh 120` at native 1440p, from the copy of the save to the start of Corneria
(`perf_120.log`, `RECOMP_PERF=1`): 100 to 121 fps in the menus and the briefing, 55 to 118 fps in
Corneria, 41 at worst. Average interval 9 to 14 ms (worst cases 17 to 52 ms). The graphics card is not the
only cause: 6.7 ms of real GPU work per frame (`RECOMP_GPU_PROFILE`, including 2.2 ms for the
fragment-less `shader_graph_default` depth pass), close to the 8.33 ms budget. The CPU side becomes the limit
before it does: the GPU thread (NVN → Vulkan translation) is busy 3.6 to 7.6 ms per frame, of which 2.8 to
6.7 ms in `nvn_execute` (mostly `DrawElements`). The user is staying at 60 Hz for now: to be
optimized later (draw translation, then DLSS for the GPU share).

What limited it to 50 fps, in the order in which it showed up:

1. **Synchronous translation**: each `nvnQueueSubmitCommands` translated the work to Vulkan on the
   game's render thread (≈ 3.5 ms). → `runtime/os/nvn_gpu.cpp`: a **GPU thread** that executes the
   submissions in order; **real `NVNsync`s** (pending as soon as a `FenceSync` is submitted,
   signaled when the GPU thread reaches it, after the Vulkan work has finished); real `nvnSyncWait`,
   `QueueFenceSync/WaitSync/Finish`.
2. **Hidden HLE costs**: `bind_handle` copied the entire texture pool (~800 descriptors) for
   every handle (1.8 ms/frame) → `Table::with_key` (access under lock without a copy);
   `mem_valid` called `VirtualQuery` (≈ 27 µs, 1.6 ms/frame for `ReportCounter` alone, and the
   game's render tasks paid for it too) → per-thread cache invalidated on every decommit.
   Outcome: GPU thread 4.1 → 0.8 ms/frame, the game's render tasks 3 → 0.7 ms.
3. **GPU clocks**: the `ReportCounter` counters carried ns since Windows boot,
   `nvnDeviceGetCurrentTimestampInNanoseconds` ns since launch → same base (19.2 MHz).
4. **Engine frame limiter**: without `out.desired_frame_time` (default 0), it targets ≈ 18.2 ms (open
   loop: period + unplanned work). The variable is injected as 0.004 into
   `veclipse_build.cvar` (virtual romfs, the `.nup` is not touched): the game produces frames as fast as it can
   and it is the **virtual display** that sets the pace, like the console's vsync:
   * the frame is displayed at the first free virtual vblank (the GPU does not wait: only presentation
     is aligned to it); `nn::vi::ListFrameHistory` reports these times (FrameInfo, 0x28 bytes: state 2,
     number, 0, display tick, end tick);
   * `nvnWindowAcquireTexture` waits if 2 frames are already waiting to be displayed (back-pressure
     from the 3 window textures);
   * the host swapchain is in MAILBOX mode (`RECOMP_HOST_FIFO=1` for FIFO).
5. **Resolution**: virtual display chosen from the host's display;
   `render.resolution_scale(_console) = 1.0` and `render.dynres_enabled = false` injected: internal rendering
   at the output resolution (the console renders at 50% then upscales; `RECOMP_NATIVE_RES=0` for that behavior).

Generic mechanism: `build/full/romfs_override/<file>` replaces a file of the romfs.
Rendering variables spotted in `main`: `render.dlss_allowed`, `render.dlss_preset`,
`render.dynres_*`, `render.present_resolution_x/y`, `draw.scene_resolution_scale_override`…

## Known limitations / blockers

1. **C++ exceptions**: 3,144 functions in main have an LSDA (personality imported from the SDK).
   If the game really throws exceptions, an unwinding that crosses the recompiled code will be
   needed (entry at the *landing pads* = mid-function entries, already supported,
   + discarding the host frames). To be handled with the HLE of `__cxa_throw`/`_Unwind_*` (Phase 2/3).
2. **Non-standard returns**: `ret` is translated to `return` (the caller is assumed to be the
   target). Verified in bench mode by the shadow stack (`RECOMP_CHECK_RET`); the SDK's
   `longjmp`/coroutines will have to be handled in the HLE.
3. **Data imports** (GLOB_DAT to SDK objects): for now they point into the
   thunk area; the HLE runtime will have to give them real storage.
4. **Unhandled instructions**: none in main. Still unimplemented (absent from main):
   FP16 arithmetic, a few rare saturating operations (`sqabs/sqneg`, immediate `sqshl`, `sqdmull`…),
   crypto, SVE; they are emitted as `rt_unimpl`, which stops and gives the address.
5. **Performance**: the CPU state lives in `ctx` (memory); every guest memory access may
   alias `ctx`, which prevents gcc from keeping the registers in registers. Next step:
   guest registers in local variables (written back/reloaded at calls), lazy flags.
6. **Coverage of whole-function tests** limited by the random states (many
   pointer faults); instruction-by-instruction fuzzing covers the semantics.
7. **FPSR** (cumulative exception flags) is not updated; FPCR.AHP not handled.
8. **svc in main**: main contains 4 real `svc`s (`svc 0x34` WaitForAddress, `svc 0x35`
   SignalToAddress). Done in Phase 2: the emulated kernel handles them like those of the SDK.

Open items after Phase 2:

9. **Rendering (next step, Phase 4)**: NVN is replaced at the API level (done in Phase 3), but
   the commands are not executed. What is needed: record the command buffers, handle the
   states, the textures (formats, "packaged"/block-linear layouts), the
   texture/sampler pools, and **translate the precompiled shaders** (the game's NVIDIA GPU binaries)
   to SPIR-V for a Vulkan backend. DLSS (subsdk2): stubs, the engine receives a
   1×1 resolution from `nvnDlssNetworkResize` (to be made consistent or disabled).
10. **C++ exceptions not handled** across the recompiled code. The unwinding (the SDK's libunwind)
    walks the *guest* stack correctly, but the installation of the final context (jump to the
    *landing pad*) will have to be intercepted: throw a host exception caught by the recompiled
    function that owns the landing pad (identified by its LSDA), which resumes at that label.
11. **Unhandled SDK instructions** (absent from main, emitted as `rt_unimpl`): mostly
    scalar SIMD (6,672 `?scalar simd` words, immediate `sqshl`, vector FP16…) and 4,752
    "undef" words (data in `.text`). They have not been reached so far.
12. **Simplified kernel**: one global lock, priorities and cores recorded but not applied,
    `MapMemory` by copy, no true shared-memory aliasing (a single mapped view).
13. **Services**: many stubs ("success + zeros"); `GetInfo 32` unknown;
    `ldr:ro`, `ectx:aw` and several new `am` commands are still just logged.

Open items after Phase 3:

14. **Resolved (2026-11-08)** — lost wakeup in `WaitProcessWideKeyAtomic`, see "Beyond the
    title screen". Original diagnosis, for the record:
    **loading of `prologue_cin` stuck in Wwise**:
    `AK::AudioMgr` (thread 282) holds the Wwise global lock (`main+0xf0f3b68`) and waits for a
    slot in the type 3 task queue (limit 1, counters at `main+0xf0f3c70`, limits at
    `+0xc90`); `AK::BankMgr` (thread 280) is loading a bank and waiting for a read from
    `AK::StreamMgr`, whose I/O thread is idle. The 3 Wwise workers sleep on their
    semaphore (count 0). With no bank loaded, the prologue does not load ("Async hint"
    absent) and pressing A does not start the tutorial. It is a **race**: already present before
    the rewrite of the kernel waits (18:49 run), got through only once (18:45).
    Leads: scheduling by core and priority (the emulated kernel runs everything in parallel),
    StreamMgr's timing heuristics, the game's low-level I/O hook.
15. **Frame pacing**: resolved — stable 60 fps (120 with `RECOMP_REFRESH=120`), see "Performance,
    frame pacing and resolution". With no geometry on the title screen, the real load of a gameplay
    scene remains to be measured.
16. **Rare hang at startup**: seen ≈ 3 times in about fifty launches on
    2026-11-08, always around 0.95 s right after thread 260 is created (before `vrender_create`),
    then 0 times in 12 attempts with `--dump`. Not reproduced under observation; relaunching is enough.
    Probably the same lost wakeup as limitation 14: not seen again since the fix.
17. **Applets** (`ShowControllerSupport`, software keyboard, errors): not emulated; having a
    controller connected avoids the first one.

Open items after Phase 4 (rendering):

18. **Textures**: packaged textures are deinterleaved and uploaded (2026-11-08);
    `CopyBufferToTexture` and `ClearTexture` are executed (2026-11-09). Remaining:
    * non-packaged textures written directly by the CPU (neutral gray);
    * tracking of rewrites (upload on first use only);
    * packaged 3D textures;
    * the row stride of copies (`SetCopyRowStride`, data assumed tightly packed);
    * `EvaluateDlss` (to be done as a blit); `CopyTextureToTexture` is done (7th pass), including
      depth ↔ color copies (8th pass);
    * `CopyBufferToBuffer`: resolved in the 8th pass (GPU copy in command order).
19. **Resolved (2026-11-09, 7th pass)** — global-memory compute shaders, translated with
    `GL_EXT_buffer_reference` and a pool table in bank 0 (see "7th pass").
20. **Untranslated stages**: 80 out of 435 since the 8th pass, none requested in 10 min of play. These are
    79 tensor-core compute shaders, which make up the console's DLSS network, replaced by our HLE. The
    last one is a global-memory fragment shader.
21. **Resolved (2026-11-09, 6th pass)**: texture and image handles of compute shaders
    (bank 0), see "Rendering fixed". The rule "images after the last texture read" assumes
    that the last declared texture is read; to be watched on other compute shaders.
22. **Resolved (2026-11-09)** — separate texture / sampler handles: layout of
    bank 2 established (see "The cutscene is displayed"); the main material is translated.
23. **Resolved (2026-11-23)** — integer vertex attributes (`R8G8B8A8_UINT`…) read as floating-point `vec4` by the
    translated shaders (validation error `Input-08733`): typed according to the format at pipeline time (see
    "Integer vertex inputs" at the end).
24. **Exact cause of the cutscene TDR unknown**: the dispatcher's safeguard avoids it
    (two complete runs), but no infinite loop was measured and any modification
    of shader `00f1ea3b370dd924` was enough to make the failure disappear. It is probably
    the driver's compilation of these very large shaders (≈ 200 variables live across
    the `switch (pc)` dispatcher). A structured control-flow output (loops and `if` instead
    of the dispatcher) would reduce the pressure on registers. If a hang reappears:
    `RECOMP_GPU_DIAG=1 RECOMP_GPU_SERIAL=1` identifies the draw.
25. **Visible defects of the cutscene**. Fixed in the 6th pass: "woven" patterns, flipped
    image, black room, blue sphere, black fur. Fixed in the 7th pass: stepped
    rings (inverted NVN filters) and gray haze (volumetric fog not translated). Fixed in the
    8th pass: black blocks in the depth-of-field blur (target views whose mip level was ignored).
28. **Resolved (2026-11-09, 8th pass)**: 1×1 textures and blocky text. `nvnQueueFinish` did not
    submit the recorded Vulkan work, and the game reused its staging memory too
    early (see "8th pass"). The neutral-gray workaround has been removed.
27. **Cutscene frame rate: resolved** (8th pass), stable 60 fps at 1440p. The banks have been
    moved to uniform buffers and submission has become asynchronous. What remains: stutters at
    scene changes (textures uploaded on first use, pipelines created synchronously).
    Leads:
    * background texture preparation;
    * persistent pipeline cache;
    * background pipeline creation;
    * cheaper shaders (structured output instead of the dispatcher, limitation 24).
26. The pool audit (`RECOMP_POOL_AUDIT`) shows that the GPU does read the game's memory in
    place as long as the device is alive: the `VK_EXT_external_memory_host` import is reliable,
    with no copy and no re-read.
29. **Resolved (9th pass)**: GPU crash at the start of the training mission (write to address 0). A depth
    image was used as a color target, because two texture objects with the same address shared one
    Vulkan image regardless of their format (see "9th pass"). The buffer initialized with a null pool had
    nothing to do with it.
30. **Holographic towers of the training mission** (`s_tutorial_procedural_building01`): resolved (13th pass).
    Only their edges were visible; their vertex shader (`7f3471f3fcda1e01`) performs a rotation using
    sine and cosine, and these were translated in radians whereas the GPU takes them in turns.

### Is clang/LLVM needed?

Not for now: gcc 16 (mingw) compiles the generated code without problems, handles
`[[gnu::musttail]]` (guaranteed tail calls, even at -O0) and 128-bit `__atomic` (`-mcx16`,
libatomic). clang would become interesting for: (a) the compile speed of the ~4 GB of C++
of main (to be measured), (b) `[[clang::preserve_none]]`/custom calling conventions to
pass guest registers in host registers, (c) the MSVC ABI if we link against MSVC libs
(Vulkan/SDL also work with mingw). Recommendation: install LLVM when we tackle the full
generation of main and compare the times.

### Rendering fixed (2026-11-09, 7th pass: review of the whole cutscene)

- **Sampler filters**: the NVN enumerations are 0-based, in GL order (min 0 NEAREST, 1 LINEAR,
  2 NEAREST_MIPMAP_NEAREST, 3 LINEAR_MIPMAP_NEAREST, 4 NEAREST_MIPMAP_LINEAR, 5 LINEAR_MIPMAP_LINEAR; mag 0 NEAREST,
  1 LINEAR; wrap 0 CLAMP, 1 REPEAT, 5 CLAMP_TO_BORDER, 6 MIRRORED_REPEAT, 7 CLAMP_TO_EDGE). Established on the
  game's 11 samplers (`RECOMP_SAMP_LOG=1`). The old table swapped linear and nearest: the 3D display LUT read with
  nearest filtering produced the elliptical rings in steps (6 steps → continuous gradient, verified on
  frame 3600). `RECOMP_OLD_FILTERS=1` restores the old table (diagnostic).
- **Robust presentation**: swapchain recreated when it is out of date (window minimized or resized); with no
  swapchain image, the frame's work is submitted anyway and the snapshots continue (they used to stop at 134 s).
- `RECOMP_DRAW_WATCH` prints the sampler of each texture (`éch. id min/mag`).
- **Missing shaders**: 50 shaders from parts 2 to 5 and from the training were missing (skin, hair, Venom terrain,
  effects; up to 887 draws skipped per frame after the cutscene). Dumped again over 10 min of gameplay
  (`RECOMP_DUMP_SHADERS=1`) then translated: **351 stages out of 435** (153 before), no draw is skipped anymore.
- **Compute global memory** (`LDG`, `STG`, `ATOMG`, `RED`) translated with `GL_EXT_buffer_reference`. Guest
  addresses are host pointers into the NVN pools; they come from the buffer descriptors of bank 0 or from
  game data (the fog light reads pointers stored in a uniform buffer). The runtime imports
  all NVN pools (`VK_BUFFER_USAGE_SHADER_DEVICE_ADDRESS_BIT`, `VK_MEMORY_ALLOCATE_DEVICE_ADDRESS_BIT`) and writes
  a table at the end of bank 0 (0x600): number of pools, then guest base, Vulkan address and size. Every access
  goes through `gxl()`, which first tries the last pool found. Outside the pools: reads return 0 and writes are
  ignored, so there is never a GPU fault. 8/16-bit accesses within the 32-bit word (writes via
  `atomicAnd`/`atomicOr`), 32-bit atomics (INC, DEC and floating-point addition by compare-exchange).
  `RECOMP_NO_GLOBAL_MEM=1` skips these compute shaders.
- **Compute bank 0, full layout**, verified against the total size (byte 0xba) on 0098, b775, ff25 and
  the fog light: 0x10, inline data (byte 0xa9, in words, rounded to 16 bytes), 16 bytes per uniform
  buffer (0xb1), 16 bytes per storage buffer (0xb2: guest address, size), 8 bytes per texture (0xb3), per
  separate texture (0xb4), per separate sampler (0xb5), per image (0xb6). `c0` line of the `.meta` files: 7 numbers.
  The inline data comes from `nvnCommandBufferPushComputeConstants`, now copied at record time
  (never called in the cutscene: the stages concerned are not executed there).
- **Image atomics** `0x593` `SUATOM` (with return value) and `0x59f` `SURED`, handle in a constant bank:
  `imageAtomic*` on an `r32ui` declaration of the same array. Established on `fog_noise_height`, which accumulates
  density and 10:10:10 color in a 3D image, then saturates with OR.
- **Complete volumetric fog**, which removes the gray veil: `volumetric_fog_light` (global memory) and
  `fog_noise_height` (image atomics) now run. Without them, the integrated volume contained garbage and
  added a gray haze that grew with distance, hence a light gray space sky and washed-out objects.
- **Dynamic texture offsets**: `TLD4.AOFFI` via `textureGatherOffset` (6 signed bits at bits 0 and 8),
  `TEX`/`TLD.AOFFI` (4 signed bits per component) added to the coordinates; 8/16-bit shared memory and 32-bit
  `ATOMS` (signed min/max by compare-exchange).
- `RECOMP_DISPATCH_LOG=1`: each compute program executed (once), with the layout of its bank 0.
- **`CopyTextureToTexture` executed** (skipped until now): `vkCmdCopyImage` when the sizes are equal, otherwise
  `vkCmdBlitImage` (NVN flags 1 linear filter, 4 / 8 mirrors). The game uses it to copy each 1024×1024 shadow map
  into the 8192×4096 depth atlas: without the copy, the tiles kept stale shadows, hence intermittent dark blocks
  (holographic planet) and a briefing room with no cast shadows or light shafts.
  `RECOMP_NO_TEX_COPY=1` restores the old behavior (diagnostic).
- **Pixel-for-pixel presentation**: a bordered window the size of the screen only has a reduced client area
  (2560×1421 on a 1440p screen); the 2560×1440 image was downscaled into it with linear filtering, hence blurry and
  slightly squashed. New setting `window_mode` (`borderless` by default, or `windowed`), `RECOMP_WINDOW`,
  `--window`; Alt+Enter or F11 toggles in game. Nearest copy when the sizes match, aspect ratio
  preserved (black bars) otherwise; swapchain recreated when the window changes size.
- **Still untranslated (84 stages, never requested in 10 min of gameplay)**: 78 tensor-core compute shaders (`LDSM`
  `0x83b`, `HMMA` `0x23c`/`0x23a`/`0x237`/`0x240`), opcodes `0x8a5`, `0x3a1`, `0x3c4`, `0x2a5`, and one fragment
  shader with global memory (address in graphics bank 0, 0x5b0). See the 8th pass: 80 remaining.

### Fixes and frame rate (2026-11-09, 8th pass)

**Remaining defects fixed**

- **Depth blur (black blocks)**: render target views ignored their mip level and their layer.
  The passes that build the depth pyramid (SAO, blur) were all writing to level 0. The level and the
  layer of each view are now captured when `SetRenderTargets` is recorded, because the game reuses its
  view objects. `render_view()` creates the matching Vulkan view, and the draw takes the size of that level.
- **Depth ↔ color copies** (`CopyTextureToTexture`): routed through an intermediate buffer
  (`vkCmdCopyImageToBuffer` then `vkCmdCopyBufferToImage`), because Vulkan forbids `vkCmdCopyImage` between these
  aspects.
- **`CopyBufferToBuffer` in GPU order**: the copy is done on the GPU, between the imported pools.
  The source is snapshotted at record time, up to 4 MB. The CPU no longer performs the copy at
  submission time, ahead of the work that precedes it. `RECOMP_CPU_BUFFER_COPY=1` restores the old behavior.
- **Shaders: 355 stages out of 435.** New decodings:
  - `UIMAD.WIDE` (`0x2a5`, `0x8a5`), uniform `UFLO` / `UPOPC` / `UBREV` (`0x0bd`, `0x0bf`, `0x0be`);
  - `REDUX` (`0x3c4`, warp reduction into a uniform register: `subgroup*`), operation in bits 78-80;
  - `0x3a1`, read as `ATOMS.POPC.INC`.

  The remaining 80 are not used:
  - 79 tensor-core compute shaders (`LDSM`, `HMMA`). These are the layers of the console's DLSS network (API
    `nvnDlssNetwork*`). Our HLE replaces DLSS with rendering at native resolution, so they are never launched.
  - one fragment shader with global memory, unused.
- **1×1 textures and text rendered as blocks: cause found** (former limitation 28). `nvnQueueFinish` did not submit
  the Vulkan work already recorded. The game, believing the GPU was up to date, reused its transfer memory, and the
  copies of the default 1×1 textures read other data. The fix:
  - `nvnQueueFinish` now submits and waits;
  - the sources of `CopyBufferToTexture` are snapshotted at record time (4 MB at most).

  The workaround is removed: the real content is copied and the text is correct. `RECOMP_FINISH_NO_FLUSH=1`,
  `RECOMP_COPY_IN_PLACE=1` and `RECOMP_SKIP_COPY_TEX_1X1=1` reproduce the old behavior.

**Frame rate: from 42-53 fps to a stable 60 fps (cutscene, 1440p screen, RTX 5070 Ti)**

`RECOMP_GPU_PROFILE=N` measures, with timestamps, each draw and compute dispatch of frame N. Initially, frame 2700
cost **18.43 ms of GPU time**. The main material took 5.84 ms of it (29 draws), depth-only 2.99 ms
(392 draws), the fur (`fur_vertex_color`) 2.6 ms. Rendering was therefore limited by the cost of the shaders, then
by the wait for the GPU on the translation thread.

1. **Constant banks as uniform buffers** (`glsl.py`, `create_layouts`).
   - **Before**: each `c[bank][offset]` read by a shader was a load from a storage
     buffer. On the console, it is a direct operand of the instruction.
   - **Now**: each bank is a 64 KB `uniform` block in `scalar` layout (`uint d[16384]`).
     The NVIDIA driver reads these blocks through the constant cache, and a known offset becomes a direct
     operand again.
   - **Result**:
     - frame 2700: 18.43 → **9.7-10.6 ms** of GPU time;
     - main material: 5.84 → 1.19 ms;
     - depth-only: 2.99 → 1.48 ms;
     - pre-pass: 1.55 → 0.36 ms.
   - **Constraints**: the game's buffers are bound with 64 KB at most (`maxUniformBufferRange`). An address not
     aligned to `minUniformBufferOffsetAlignment` would be copied into the ring; this case has not been observed,
     NVN aligns to 256. Binding 31 remains a storage buffer for `RECOMP_DBG_SSBO`.
2. **Asynchronous submission** (`vk_render.cpp`, `Vk::Slot`).
   - **Before**: each `FenceSync` submitted the work then waited for the GPU to finish. Translation and
     GPU execution added up: 2 to 3 ms + 12.6 ms per frame, with missed frames (33-35 ms).
   - **The slots**: each recording takes one of 6 rotating slots, which holds a command
     buffer, its descriptor pools (chain extended if needed), its 16 MB constant ring and
     its intermediate buffers.
   - **Synchronization**: a slot is reused when a **timeline semaphore** shows that its
     previous submission has finished. A full barrier at the head of each buffer keeps the same execution order
     as before on the GPU.
   - **End of a submission**: a completion thread signals the game's `NVNsync` objects when the GPU has actually
     finished (`vkr::flush_async` + `vkr::when_done`).
   - **Presentation**: it no longer waits for the GPU. Acquisition uses one semaphore per slot and the end
     of the copy one semaphore per swapchain image.
   - **Cases that remain synchronous**: `nvnQueueFinish`; the diagnostics that read back from the GPU (captures,
     profiler, `RECOMP_DBG_SSBO`); `RECOMP_SYNC_FROM`, `RECOMP_GPU_DIAG`, `RECOMP_DRAW_WATCH`; and
     `RECOMP_SYNC_SUBMIT=1`, which restores the old behavior.
   - **Result**: the GPU thread goes from 14-15 ms to **2.3-2.9 ms per frame**. In the heavy scene,
     the average interval is 16.67 ms, with spikes at 18-27 ms instead of 33-35 ms. Rendering is
     unchanged on the snapshots checked (frames 2100, 2701, 3300, 3900 and 4500).
3. **Deswizzling of large textures on several cores** (strips of ≈ 1 MB, 8 threads at most). It
   is used at scene changes, where hundreds of MB of textures are uploaded on first use. One
   spike went from 205 to 146 ms in one test.

**What remains**

- **Stutters at scene changes** (60 to 800 ms, including the game's own loading). They come from the textures
  uploaded on first use (creation, deswizzling) and from the pipelines created synchronously. Leads:
  - prepare the textures as early as `nvnTexturePoolRegisterTexture`, in the background;
  - use a pipeline cache.
- **Fur**: about 1.6 ms for a single pre-pass draw, because of fill rate (stacked layers
  with alpha test). This is the cost of rendering at native resolution: the console renders at about 50% then
  upscales with DLSS.
  - With a 6 ms margin at 1440p, 60 fps holds.
  - At native 4K (`RECOMP_RESOLUTION=2160`, measured on the cutscene), it holds too. Frame 2700 costs
    **13.0 ms of GPU time**, including 2.91 ms for the main material. The average interval is 16.67 ms, with
    spikes at 17-20 ms (a few at 31 ms) outside scene changes.
  - To go beyond that (4K at 120 Hz, heavier gameplay scenes): real DLSS (after V1: `EvaluateDlss`
    and the NVIDIA SDK) or `native_resolution = 0`.
- **Structured control flow** (limitation 24): the shaders keep the `while (true) switch (pc)` dispatcher;
  257 of the 355 have no loop and could be structured. This is the next GPU gain, but it is no longer
  needed for 60 fps at 1440p.

### Sound (2026-11-09)

The game (Wwise) writes its final mix into a single `nn::audio::OpenOutputStream` stream.
- **Format**: `StreamFormat` = {sample format, channels, sample rate, reserved}, i.e. 5, 2, 48000, 0:
  32-bit float, stereo, 48 kHz. The old code read these fields in the wrong order.
- **Writes**: the game writes in blocks of 512 frames.
- **Confirmation**: Lichii's log describes the same stream (`OutputStream-0=>2ch48kF32`).

**How it works**
- `hle_audio.cpp` gives each stream a 100 ms buffer (stereo float). It converts the game's format
  (8, 16 or 32 bits, float; mono duplicated, 5.1 downmixed) and applies the gain from `SetOutputStreamGain`,
  read from `s0`.
- `audio_out.cpp` opens the default Windows output in shared-mode WASAPI, event-driven, with a 40 ms
  buffer. The format is 48 kHz stereo float, converted by Windows to that of the sound card
  (`AUTOCONVERTPCM`).
- The render thread calls the HLE mixer for as many frames as the card requests. **The sound card's
  clock therefore paces the consumption of the game's streams**, with no drift between two clocks. The stream's
  event is signaled as soon as there is room.
- With no device, or if it disappears, the previous virtual clock takes over (the game never waits).
  The output is reopened every second.

**Measurements over 70 s** (title screen then cutscene; card: 48 kHz, 8 channels):
- 512 frames per write, exact consumption of 48,000 frames/s, **0 underruns**, nothing clipped;
- peaks from 0.02 to 0.31 depending on the scene, of the same order as in Lichii (0.17 to 0.19);
- the abrupt jumps observed are attacks of the game's sounds, not buffer seams.

`RECOMP_AUDIO_WAV` records the mix, which makes it possible to check without speakers.

**Opus**: the game creates 16 "hardware" decoders, mono, 48 kHz, 20 ms frames. No packet reaches them in
70 s. This profile is that of online voice (GameChat, disabled): the cutscene does not depend on it. These
decoders therefore always return silence. The packets are logged (`RECOMP_AUDIO_LOG`) in case
another part of the game uses them; libopus would then be needed, and it is absent from the machine.

**Limitations**: latency of about 100 to 140 ms (stream buffer plus Windows buffer). A change of
default device during play is not followed, unless the old one disappears.

### Checking against Lichii (reference emulator)

The official copy of Lichii (Eden-based) runs this game. Its CLI, `eden-cli.exe`, serves as the reference.

**Launch**
```bash
EDEN_NX2_HIDE_WINDOW=1 EDEN_NX2_KEY_SCRIPT="10:4,10.15:-4,12:4,12.15:-4" \
  eden-cli.exe --filter "*:Info Service.LM:Trace" -c copie-de-sdl2-config.ini -g "<jeu>.nup"
```
- `KEY_SCRIPT`: seconds:SDL code, negative = release; the A key is the A button.
- Configuration: a copy of `%APPDATA%\eden\config\sdl2-config.ini` with `audio_muted=true`, so that
  the test run plays no sound.
- The `Service.LM` filter makes the game's log ("Log Text:") appear in
  `%APPDATA%\eden\log\eden_log.txt`. These are the same lines as our `[lm]` lines: this lets us compare
  progress (package loads) without any picture.
- With the window hidden, the frame captures (`EDEN_NX2_FRAME_CAPTURE`, `EDEN_NX2_FRAME_DUMP`) do not
  trigger: they require a visible window.

**Result of 2026-11-09**
- Same startup sequence as the recomp (romfs, `nvn`, `bootstrap`, `global`).
- Lichii is in `NORMAL` mode (handheld) with an HDR display; we are in `BOOST` (docked) and SDR.
- Lichii has a save: there the game goes to the menu (`mp_rewards`, `post_venom_ending_flow`). With no save,
  the recomp starts the prologue.
- For audio, Lichii's log gives a peak every 2 s: title screen level 0.015-0.020,
  versus 0.020-0.023 on our side.

### Comparison with Lichii and fixes (2026-11-09, 9th pass)

Lichii's captures (visible window, `EDEN_NX2_FRAME_CAPTURE`) serve as the rendering reference. Lichii
itself has display defects at the bottom of the screen, unrelated to rendering: we ignore them.
`compare_frames.py` (scratchpad) matches each capture with the most similar recomp snapshot
(thumbnail correlation) and puts them side by side.

**Fixes**

- **Guest clock at 31.25 MHz** (counter frequency of the Switch 2; 19.2 MHz is that of the Switch 1).
  With 19.2 MHz, the game simulated only 61% of real time: the cutscene lasted 1.63 times too long.
  It now reaches the training at 228 s, versus 232 s in Lichii. `RECOMP_CNTFRQ` changes the value.
- **Controller read only when the window has focus.** A game being played elsewhere with the same controller
  was also driving the game: 17 presses of Start had paused the cutscene during a test.
  `RECOMP_BACKGROUND_INPUT=1` restores the old behavior.
- **Stale packaged textures** (noise veil over the training scenery). A
  new packaged texture created at the address and size of an old one reused the Vulkan image of
  the old one, with its content. Now, a 64-bit hash of the uploaded content is compared with
  memory: identical content, the image is reused; different content, it is uploaded again into the same image.
  Over the full cutscene: 675 textures and 2.6 GB uploaded, instead of 3,047 textures and 9.7 GB without
  reuse.
- **Checkerboard on the ship (ambient occlusion)**. In the training, the Arwing's blue wing was dark
  and covered with squares of about 16 pixels; in Lichii it is a uniform blue. The checkerboard was already
  present at the output of the opaque pass (`RECOMP_RT_SNAPSHOT`). With `RECOMP_SKIP=ssao`, it disappeared:
  the culprit was the ambient occlusion (SAO: depth pyramid, computation at one third of the resolution,
  two blurs, upscale).
  - **Cause**: the `LDS` / `STS` shared-memory instructions of recent architectures address
    `[Ra.Xn + URb + imm]`. The scale n is 1, 4, 8 or 16 (bits 78-79) and multiplies the register. The
    translator ignored it. The two SAO blurs store a pair of floats per thread at `[R28.X8]`:
    the 256 threads were writing over one another and reading their neighbors' values.
  - **Fix**: scale decoded in `sass.py`. `glsl.py` (`saddr`) multiplies the register and adds the
    uniform register of the `0x988` form. 11 compute shaders change meaning, including the two SAO
    blurs; the other 9 are not launched during the cutscene.
- **GPU lost at the start of the training (former limitation 29)**. The game reuses its memory for
  resources of different formats. The portrait of the dialogue window (306×265 targets) is rendered into
  memory that had been used for other images. Yet two texture objects with the same address and the same size
  always shared the same Vulkan image, in the format of the first one. A depth image
  (D32F+S8) was thus used as an RG16 color target, and an RGBA16 texture as a depth buffer: invalid
  usage, write to address 0 and loss of the GPU about 8 s after the start of the playable training.
  - **Fix**: `by_addr` keeps all the images created at an address. A new texture object shares
    an image only if the shape and the **memory layout** are the same (same format, or linear / sRGB
    variants: `same_layout`). A packaged texture placed on the memory of a former render
    target also has its own image, with its uploaded content. Otherwise, a new image, reused afterwards for
    that address and that format.
  - **Result**: the training is playable (rings, "Nice work, Fox", next lesson) without losing the
    GPU. The same fault also served a BC1 texture in a BC7 image from an earlier scene.

**Checks**
- Shot from the user's capture (Arwing in profile above the grid, frame 13,530 with
  `RECOMP_AUTOPRESS=1`): the wing is a uniform blue, as in Lichii.
- Full cutscene with both fixes: lines up with Lichii's captures (Peppy, Pigma,
  cockpits, approach to Venom), without losing the GPU.
- Training playable for 140 s without losing the GPU (before: loss about 8 s after it started).

**What remains**
- Holographic towers of the training (limitation 30).
- The other 9 compute shaders whose shared addressing changed are not launched during the cutscene:
  their effect will be visible later in the game, with no verification so far.

### All the game's shaders, without playing (2026-11-09, 10th pass)

After a first real 10-minute play session, 50 shaders were missing (53 invisible effects: thrusters, trails,
boost, charged shots, shield, Venom tanks, holograms, cockpit screens…). The dumps made in-game only
covered the parts already reached. The shaders are therefore now extracted directly from the romfs.

**Where the shaders are**
- `romfs/data.zip` (15.6 GB in the patch content) is a **ZIP64** archive preceded by a `VZIP` header.
  - 114,154 entries, whose names are 64-bit hexadecimal hashes.
  - Declared method 0, but the data is **chained 64 KB LZ4 blocks**: u32 compressed size (bit
    31: stored block), then the block, which can reference the previous 64 KB of decompressed data.
- **2,828 shader packages** (signature `0x19866891`, 40 MB in total). A package contains:
  - a header: u32 signature, u32 code size, u32 control section size, u32 0, u64 hash;
  - then the code, with constant bank 1 between `ctl[0x40]` and `ctl[0x44]`;
  - then the NVN control section (`0x98761234`).
- The hash `sha1(code[:ctl[0x38]])` is the runtime's: 795 packages match a shader already dumped in-game.
- The 18.7 MB `VIPR` file contains 165 other control sections, in another format (without the code next to
  them); probably the video player's programs, never requested so far.

**Tool**: `python -I shaders/romfs_shaders.py` reads the `.nup` read-only: the `data.zip` index, the
first block of each entry (≈ 2.2 GB), then the packages. It writes `h<hash>_r.ctl/.bin/.cb1` into
`build/full/shaders/`. Then `python shaders/shaderc.py -j 12` (about 40 s).

**Result: 2,388 stages translated out of 2,468** (355 before). The remaining 80 are not used: the 79
tensor-core compute shaders of the console's DLSS network, and one fragment shader that uses global memory.

Instructions added for the new shaders:
- `0xf63`: `TLD4` (gather) with the handle in uniform registers, like `0xf60` / `0xf6c`;
- `0xabb`: `ULDC` with a uniform index (`ULDC.64 UR4, c[0x6][UR4+0x10]`, offset table of a blur);
- `PIXLD`: sample count and coverage mask (our targets have a single sample).

**Safety net**: a shader that is neither translated nor already dumped is now written automatically
to `build/full/shaders/` during play ("shader inconnu", unknown shader, in the log); it is then enough to run
`shaderc.py` again.

**Check**: title screen, main menu, new campaign, Great Fox and General Pepper's call (scenes
never seen before): 0 missing shaders, 0 skipped draws.

**Save data**: this test navigated the menu and started a campaign that was recorded in the
player's save. `RECOMP_SAVE_DIR=folder` now keeps the tests' save separate.

### Wrong 3D models after a level change (2026-11-09, 11th pass)

Reported by the user in Meteo (asteroid field).

- **Cause**: each NVN memory pool is made visible to the GPU through a Vulkan import of host memory
  (`VK_EXT_external_memory_host`), then kept forever in `g.pools`. But an import shows the GPU the
  physical pages present at the time of the import. On a level change, the game frees its pools, unmaps
  their memory (`UnmapPhysicalMemory`), then remaps the same addresses for the new level's pools.
  `find_pool` found the old import covering those addresses: the GPU read the new level's vertices, indices
  and constants from the old pages.
- **Evidence in the session log**: from 470 to 479 s (loading Meteo), 9 remapped ranges were
  still covered by imports made at 393 s, with no new import. The full run from the cutscene
  to the training reproduces it too (2 ranges at 228 s).
- **Fix**: `nvnMemoryPoolFinalize` goes through the GPU queue (`PoolReleased` item, after the commands
  already submitted) and calls `vkr::pools_released`. The imports covering the pool's memory are removed
  from `g.pools`; any new use of those addresses makes a new import. The removed Vulkan objects are destroyed
  in `begin_frame`, once the GPU has passed the submission that could still read them.
- `RECOMP_POOL_AUDIT` no longer reads unmapped memory on the CPU side: it counts those samples separately
  ("démappés", unmapped), the sign of a stale import.
- **Verified** on the user's next session (11 min, up to Sector X): 19 pool releases,
  no remapped range read through a stale import (`remap_check.py` script on the log), no more
  progressive corruption. Only remaining visual defect reported: the charged shot in Sector X.

### Textures never freed (2026-11-09, 12th pass)

After the import fix, the user still saw the "shaders glitching little by little": rating and lives
icons turned into solid squares, scrambled mission thumbnails, opaque HUD backgrounds, squares
next to the models with the charged shot or when passing through rings.

- **Cause**: Vulkan images were never destroyed. Over a 30-minute session: 6,170 images and
  15 GB of textures uploaded, for a 16 GB card. Past the budget, image creations failed
  silently (`vkAllocateMemory` failing: `get_image` returns `nullptr`). Draws then used a
  dummy descriptor: an effect or an icon with a transparent texture became a solid square.
- **Fix**: `pools_released` also destroys the images whose memory is in the released pool. They are
  removed from `g.images`, `g.alias` and `g.by_addr`, and the Vulkan objects are destroyed in `begin_frame` when
  the GPU has passed the recorded submission. The open render pass is closed, and the descriptor caches
  (`tex_written`, `img_written`) are cleared: a destroyed view handle can be reassigned.
- **Log**: the periodic line now gives the number of images freed and the video memory used
  relative to the driver's budget (`VK_EXT_memory_budget`).
- **Visible allocation failures**: a `vkAllocateMemory` refusal for an image is now logged
  ("mémoire vidéo refusée", video memory refused, with the memory used and the budget), instead of letting the
  texture go missing without a trace.
- **Program catalog**: `build/full/shaders/programmes.txt` gets one line per game program
  (effect name, then `stage:hash` for each shader), when it is created. Since the shaders extracted from
  the romfs have no name, this file links a reported effect (e.g. `vfx_charged_shot_…`) to its shaders.
- **Destroyed texture objects**: releasing per pool is not enough if the game sub-allocates its textures in
  pools that it keeps. Each image now counts its live texture objects (`refs`: the one that
  created it, plus those that share it). `nvnTextureFinalize` goes through the GPU queue (`TextureReleased`) and
  drops one reference. With no reference left, the image remains reusable by address (textures recreated over the
  same content, uploaded only once) in a cache capped at 1.5 GB. Beyond that, the oldest ones are
  destroyed, provided no draw has read them for 300 frames (5 s): the game sometimes copies its
  texture objects, and a copy can outlive the original. The periodic log line gives the size of
  this cache ("Mo sans objet", MB without an object).
- **Verified** on the opening cutscene then the training (14,880 frames, test save):
  video memory bounded at about 2.6 GB (the previous executable climbed to 3.9 GB at the same point, and
  without limit afterwards), 257 images destroyed, object-less cache under 1.5 GB, no allocation refusal and no
  device loss. The 17 screenshots paired with Lichii's are identical in content (HUD, portraits,
  controller, holographic city): no texture still in use was evicted.

### Sine and cosine in turns (2026-11-09, 13th pass)

The user saw "a small shader bug on all the circle-shaped holograms" (holographic spheres of
the planets on the map, rendered pinkish and without a gradient).

- **Cause**: since Volta (no more `RRO`), `MUFU.SIN` and `MUFU.COS` take the angle in **turns**: the
  compiler first multiplies the angle by 1/(2π) (`FMUL.RZ … 0.15915494`, `0x3e22f983`), and the hardware
  computes sin(2π·x) on the fractional part. `glsl.py` translated it as `sin(x)`: every angle was therefore
  divided by 2π. Of the 2,101 sines and cosines in the translated shaders, 2,096 directly follow the
  multiplication by 1/(2π) (and 5 by −1/(2π)): the convention is beyond doubt.
- **Affected effects**: 460 shaders, 71 named effects in `shaders/programmes.txt`. On the holographic
  sphere (`starmap_planet_holo_sphere`), the latitude gradient cos(π·|v − ½|) stayed near 1 instead
  of fading out at the poles. Also affected: all the `holo_advanced*` effects (transmissions included), the
  rings, selections and routes on the map, the impact sphere of the charged shot, the SSAO sample
  spiral, and the rotation in the vertex shader of the holographic buildings in the training.
- **Fix**: `sin(fract(x) * 2π)` and `cos(fract(x) * 2π)`. Full retranslation: only the 460
  files with a sine or cosine change, and only on those lines. The old cache is kept in
  `build/full/shader_cache_avant_sincos`.
- **Retranslating while the user is playing**: `shaderc.py --out build/full/shader_cache_new`, at low
  priority (IDLE class inherited by glslang), then swap the folders once the game is closed.
- **Verified** (`verif_carte.log`, `verif_sincos.log`, test saves): campaign briefing
  correct (holographic globe of Corneria with its halo, planets of the Lylat system). Cutscene and
  training compared with Lichii: 24 pairs kept instead of 17. The training shots
  (Lichii 5521 to 8521) now match at 0.87-0.98, and the **holographic towers** there are
  translucent volumes as in Lichii: that is where limit 30 came from. No device loss,
  no missing shader.

## Launcher (2026-11-09)

`lanceur.exe` (at the project root since 1.0.1, next to `recomp/`, as in the package; sources in
`recomp/launcher/`): a launch window in the spirit of the one from the native port of Star Fox
Command (SerenityG4K), in black and neon green. It builds the game on the player's PC, from **their own** game dump
(`.nup`), sets up `recomp.ini` and starts the game.

- **Technology**: dependency-free Win32, like the reference. Rendering goes through Direct2D 1.1 on a DXGI swap
  chain, text through DirectWrite (Bahnschrift font, shipped with Windows) and video through Media
  Foundation. No DLL to ship; the executable is 2.1 MB. Compilation: `python launcher/construire.py`
  (`--out other.exe` if `lanceur.exe` is open).
- **Screen**: glowing title, big "BUILD THE GAME" button, which becomes "PLAY" when the game is ready
  and shows the progress during the build. Settings, Controls, Build and Quit menu, game dump
  status, scrolling ticker, perspective grid, scanlines, FR / EN choice.
- **Background**: clips from the cutscenes, graded green (Direct2D color matrix), with a slow zoom and
  fades to black between two clips. Without footage, a holographic globe spins instead.
- **Footage**: recorded by the recompiled game itself (`RECOMP_RECORD_DIR`, `runtime/os/record.cpp`)
  during the opening cutscene: 6 MP4 clips of 9 s at 1280×560, without black bars or subtitles, in
  105 s. They come from the player's game dump and stay on their PC, in `launcher/extraits`, never
  distributed.
- **Settings** (the game's `recomp.ini`): game language (15 choices, names in their own language), resolution,
  fps, native rendering or console-like, fullscreen or windowed. The volume (`RECOMP_VOLUME`) is passed at
  launch. The background (footage or plain) and the number of compilation threads are also chosen here. Two
  buttons allow rebuilding the game or re-recording the footage. The launcher's own settings are in
  `lanceur.ini` (UTF-16).
- **Controls**: mapping of Switch buttons → keyboard (key names given by Windows, so AZERTY
  or QWERTY) → Xbox controller. Since 1.0.3 the keyboard keys can be changed on this page (section "Keyboard keys
  editable from the launcher" below).
- **Build**: `launcher/preparer.py`, run at low priority inside a job object (the whole process
  tree is stopped on "Cancel" or on closing). Steps:
  1. check the game dump (version 2.0.0, by the SHA-256 hashes in the `.nup` index, without re-reading 30 GB);
  2. extract the executables;
  3. prepare the module images;
  4. recompile (`fullbuild.py`);
  5. link, game icon included;
  6. translate the shaders (romfs then SPIR-V);
  7. record the footage.

  Each step already done for this game dump is skipped. The launcher reads the `@etape`, `@progres`,
  `@info`, `@ok`, `@saute` and `@erreur` lines, and writes the full log to `build/full/preparation.log`.
- **Game dump outside the project**: `fullbuild.py` reads `RECOMP_NUP` (passed by `preparer.py`) for the manifest;
  `shaderc.py` finds glslang through `RECOMP_GLSLANG`, then the `PATH`, then MSYS2.
- **Headless check**: `LANCEUR_CAPTURE=file.png` (`LANCEUR_CAPTURE_T=s`,
  `LANCEUR_CAPTURE_QUITTER=1`) writes the displayed image. `LANCEUR_PAGE=reglages|controles|construction` opens
  a page. `LANCEUR_ACTION=construire` starts a build with the driver script given by `LANCEUR_PREPARER`
  (never the game: a test that pressed "PLAY" had opened the real game on the player's save).
- **Game log**: before each session, the launcher renames `recomp_run.log` to `recomp_run_precedent.log`.
- **Game icon** (2026-11-10): `recomp_main.exe` carries the official icon, visible in Explorer, the
  taskbar, Task Manager and the window, whose title becomes "Star Fox - N img/s".
  - Source: the metadata of the base content of the game dump, a sequence of `[u32 kind][u32 size]` blocks.
    Block 3 is a 256×256 JPEG of 50 KB; block 1 is the NPDM, blocks 5 and 8 are the names.
  - `preparer.py` (step 5, `extraire_icone`) converts it to `build/full/icone.ico`: 7 sizes as PNG, from 256 down to
    16 px. Decoding and downscaling go through WIC, called via `ctypes`, and the PNG is written with `zlib`.
    No external program is involved: an encoded PowerShell command, started by the launcher, would look
    too much like malware to antivirus software.
  - `link.py` embeds it as resource no. 1 (windres run in `rt/` with relative paths) and
    `present.cpp` gives it to the window class. Without an icon, or without windres, the executable is built all the same.
  - The launcher shows it in its window and in the taskbar (`WM_SETICON`, at startup and after a
    build). The `lanceur.exe` file keeps its green icon: it is distributed, the game icon never
    is.
- **Fresh install verified** (2026-11-10): sources only (2.5 MB) + the game dump, in an empty folder. The seven
  steps pass without error in 51 min at the lowest priority: 3 s to check, extract and prepare, 49 min of
  recompilation, 56 s of linking and 98 s of shaders.
  - The game built this way plays the cutscene and the training (11,400 frames, no skipped draw, no
    missing shader).
  - At startup it dumps 159 shaders that are absent from the romfs (DLSS and related passes, never drawn in normal
    play). `shaderc.py --nouveaux` translates them after the footage step: the 2,388 SPIR-V files are then
    byte-for-byte identical to those of the install made while playing.
- **Package**: `launcher/paquet.py <folder> [--zip]` assembles lanceur.exe, `LISEZMOI.txt`, the sources and
  `tools/`. It refuses any file derived from the game (4.4 MB without tools).
- **Bundled tools** (`launcher/outils.py`, 2026-11-10, with the user's agreement): downloaded from the official
  sources into `recomp/outils/`, SHA-256 hashes verified (published by python.org, PyPI and GitHub):

  | Tool | Version | Role |
  |---|---|---|
  | Embeddable Python | 3.13.17 | driver script, recompiler, extraction (`._pth` set up for `site-packages`) |
  | zstandard, lz4 | 0.25.0, 4.4.5 | reading the `.nup`, the NSOs and `data.zip` |
  | capstone | 5.0.7 | the recompiler's disassembler (`a64/codegen.py`), version used for the validated code |
  | GCC (WinLibs, UCRT, POSIX) | 16.2.0 r3 | generated C++, runtime, launcher |
  | glslang | 16.6.0 | GLSL → SPIR-V (`glslang.exe` only since v14: `RECOMP_GLSLANG`) |

  `outils.py` installs only what is missing (markers in `outils/.installe/`). The archives are deleted after
  installation; `outils/LISEZMOI.txt` gives the sources, hashes and licenses.
- **GCC (WinLibs) pitfalls**:
  - it targets Windows 7 by default: `_WIN32_WINNT=0x0A00` is defined for the launcher (`lanceur.h`) and the runtime
    (`link.py`; the generated code is not touched, its cache stays valid);
  - **installed in a path with spaces, it fails at link time** ("cannot find C:/…/Projet"), even for
    a one-line program; neither the 8.3 short path nor an NTFS junction helps (GCC 16 resolves back to the
    real path). `preparer.py` (`gcc_sans_espaces`) then copies the compiler once (≈ 1 GB, 20 s) into
    `C:\ProgramData\StarFoxRecomp\gcc-<hash>`, without administrator rights;
  - GCC always adds `default-manifest.o`. The MSYS2 one is language-neutral and ld drops it in favor of a
    manifest from the program; the WinLibs one is in English (1033). The launcher therefore had two no. 1 manifests
    (".rsrc merge failure: multiple non-default manifests"). `construire.py` makes GCC find an empty
    `default-manifest.o` first, through `-B`; the game, which has no manifest of its own, keeps GCC's.
- **Package**: `launcher/paquet.py` adds `recomp/outils` to it (without the archives): 1.08 GB uncompressed.
  A package placed in a folder with spaces, built with its own tools only (`PATH` reduced to Windows,
  `RECOMP_SANS_MSYS2=1`), revealed that `capstone` was missing; it has been added since.
- **Package verified** (2026-11-10): same folder with spaces, same tools only, lowest priority.
  - The full rebuild passes in 3,091 s: 2,964 s of recompilation, 51 s of linking and 68 s of
    shaders (2,308 SPIR-V).
  - The game built this way runs for 4 min (11,554 frames at 60 fps) with no missing shader, no skipped draw,
    3.1 GB of video memory and correct frames.
  - The "lier" (link) step, redone with the icon, extracts and embeds it (14 s).
  - The package from this check (0.1) was replaced by release 1.0.0 (see below).
  - The SPIR-V files differ from those made with MSYS2, because glslang 16.6 is not 16.3: 16.6 folds more
    constants, for example `uintBitsToFloat(0x3f000000u)` → `0.5`. 400 of them, picked at random, pass
    `spirv-val` (Vulkan 1.3, scalar block layout like the runtime).
- **A/B of the 16.3 / 16.6 shaders** (2026-11-10): same executable, same cutscene (frames 1,201 to 10,800), four
  alternating runs. Mean interval 17.41 to 17.48 ms in both cases, same number of stutters, GPU time of frame 6600
  7.9 to 8.3 ms on both sides, no errors: the glslang 16.6 SPIR-V is as good as the 16.3 one.

## Version 1.0.0: SpaceAnimalsRecomp (2026-11-10)

Published under the name **SpaceAnimalsRecomp** (the launcher displays "StarFox Remake [recompiled]"):
<https://github.com/SerenityG4K/SpaceAnimalsRecomp>, GPL-3.0 license, release v1.0.0.

### Precompiled shaders (VK_EXT_graphics_pipeline_library)

- **Principle**: each shader is compiled on its own, once, into a pipeline library.
  - Vertex: "pre-rasterization" library, with the viewport, the [-1, 1] depth control and the polygon
    mode.
  - Fragment: dynamic depth and stencil, without multisample state, so that it links with any output.
  - Compute: full pipeline.
  - At draw time, all that remains is to create the vertex input and the output (formats, blending), without any
    shader, then to fast-link the four libraries: 0.01 to 0.65 ms per pipeline (`RECOMP_PIPE_TIMING=1`).
- **Dynamic states** (Vulkan 1.3, common to all graphics pipelines, set only when they change):
  face culling and winding, depth bias, test, write and compare, stencil test and operations.
  - They are no longer part of the pipeline key: 201 pipelines in the cutscene instead of 255.
  - Alpha-to-coverage, forgotten until then, goes into the key.
- **`recomp_main --precompile`**: no window, no game. It compiles the 2,388 shaders of the cache (1,137 vertex,
  1,131 fragment, 120 compute) in parallel and writes `pipelines.cache` (≈ 90 MB, `VkPipelineCache`).
  - Duration: 33.5 s cold on 16 threads (RTX 5070 Ti).
  - `pipelines.ok` keeps the marker: GPU, driver, cache UUID, shader list, size and date of the executable.
    When nothing has changed, the command stops in 0.3 s ("@saute").
  - It is run by the "pipelines" step of `preparer.py` and by the launcher before each session (progress
    "SHADERS xx %").
- **At game startup** (`warm_up`, before the first frame): all the libraries are created from the cache
  in 1.6 s. Without precompilation, it is the full compilation, with "compilation des shaders xx %" (compiling
  shaders) in the title.
  - The cache is rewritten on exit and at most once a minute if it has grown.
  - `RECOMP_NO_GPL=1` goes back to full pipelines, compiled at the first draw.
- **Validation** (Khronos layer from MSYS2, `VK_ADD_LAYER_PATH`): no errors on the libraries. In-game, a single
  kind of error, already there before: VUID-…-Input-08733, an R8G8B8A8_UINT attribute read as a floating-point `vec4`.
- **Measurement**: the "pipeline" counter of `RECOMP_PERF` covers the whole pipeline section of each draw (key,
  lookup, binding, dynamic states); its ≈ 5 s over the cutscene are a fixed cost of about 0.5 ms per frame,
  not compilations. The gain goes to the player whose driver cache is empty (first launch, new driver):
  each new material used to cost ≈ 200 ms of compilation at the moment it appeared.
- **GCC pitfall**: passing `VkGraphicsPipelineCreateInfo` by value crashed. GCC copied it with a `vmovdqa`
  (AVX write aligned on 32 bytes) into a stack that Windows only aligns on 16. `-Wa,-muse-unaligned-vector-move`
  (runtime, `link.py`) makes all these writes unaligned, at the same speed.

### Launcher 1.0

- Title "STARFOX / REMAKE [RECOMPILED]"; version read from `recomp/VERSION`.
- **FULLSCREEN / WINDOWED** choice under the main button, in addition to Settings.
- **PLAY** first starts the shader compilation (`Tache::Shaders`), then the game.
  - The tasks (build, shaders, update) go through `lancer_tache` and follow the same "@…" protocol.
  - `LANCEUR_ACTION=shaders` compiles the shaders without starting the game (check).
- **Updates** (`launcher/maj.py`, only for an installed package: `lanceur.exe` next to `recomp/`).
  - At startup, `--verifier` reads the latest release; a newer version is shown at the top
    ("UPDATE x AVAILABLE"). The check can be turned off in Settings.
  - `--installer` downloads `SpaceAnimalsRecomp-<v>-update.zip`, verifies its SHA-256 (GitHub's `digest` field, otherwise
    `SHA256SUMS.txt`), extracts it into `maj/` and installs, through `outils.py`, the tools the version requires.
  - `--finir` waits for the launcher to close, copies the files and restarts it.
- **Incremental rebuild**: each step of `preparer.py` has a signature = game dump + hash of its code + the steps
  it depends on.
  - After an update, the launcher sees `.preparation/version.ok` ≠ `recomp/VERSION` and offers
    "UPDATE"; only the steps whose code has changed are redone.
  - Unchanged objects are reused through the hash of `build.compile_one`.

### Publishing

- `launcher/depot.py <folder>` assembles the public repository. It takes the root files from `recomp/depot/`
  (English README, GPL-3.0 LICENSE, CHANGELOG, CONTRIBUTING, `.gitignore`), these notes become
  `docs/DEV-NOTES-fr.md`, and it refuses any file derived from the game and any personal trace.
- `launcher/paquet.py <folder>` produces `SpaceAnimalsRecomp-<v>-windows.zip` (91 MB since 1.0.1, slimmed
  tools included), `-update.zip` (1 MB) and `SHA256SUMS.txt`.
- New version:
  1. change `recomp/VERSION`;
  2. compile the launcher (`construire.py`);
  3. run `depot.py` in a clone of the repository, then commit and push;
  4. run `paquet.py`;
  5. `gh release create v<v> … *-windows.zip *-update.zip SHA256SUMS.txt`.

## Version 1.0.1: slimmed package and tool licenses (2026-11-10)

- **Slimming** (`launcher/outils.py`, `GARDER_GCC`): the list of useful GCC files comes from a trace of the real
  build commands, with the bundled GCC alone in the PATH: 26 files of the runtime and of the generated code compiled
  with `-v -MD`, `windres -v` (it calls `gcc -E`, hence `cc1`), the full link with `-v -Wl,--trace`, then
  the closure of the imported DLLs (PE import tables). 594 files are used (136 MB). In addition, the C/C++
  headers and the MinGW-w64, libstdc++ and libgcc libraries are kept in full: 4,093 files, 382 MB, versus 11,874 files and
  968 MB for the complete WinLibs. glslang: `bin/glslang.exe` only. `paquet.py` applies this filter when copying
  `recomp/outils` (which stays complete, with gdb, for development); `outils.py` slims what it installs, except
  with `--complet`.
- **Result**: a 91 MB package instead of 316 MB, 424 MB uncompressed instead of 1,076 MB.
- **Existing installs**: an update does not touch `outils/`; a 1.0.0 install keeps its complete GCC,
  which works. The copy in `C:\ProgramData\StarFoxRecomp\gcc-<hash>` (path with spaces) is named after
  the WinLibs archive: a complete copy already made by another install is reused as is.
- **Licenses**: `recomp/licences/` contains `THIRD_PARTY_NOTICES.txt` (each bundled component, its exact version, its
  license, the address of its source code) and the full texts. Versions read from the binaries: GMP 6.3.0,
  MPFR 4.2.2, MPC 1.4.1, isl 0.28, libiconv 1.19, gettext 1.0, zstd 1.5.7, zlib 1.3.2, binutils 2.47.20260726.
  `paquet.py` puts them at the root of the package (`THIRD_PARTY_NOTICES.txt`, `LICENCES/`), in both archives.
- **Launcher**: `construire.py` writes `lanceur.exe` at the project root, next to `recomp/`, as in the package.
  Its settings (`lanceur.ini`) sit next to it. In this layout, the launcher also checks for releases.

## Version 1.0.2: footage included, shader survey (2026-11-10)

- **Launcher background footage included**: at the user's request ("it's just my gameplay"), the 6 clips
  in `launcher/extraits/` (59 MB, video only) are in the package and in the update. `paquet.py` copies them (the only
  exception to the "nothing from the game in the package" rule); they stay out of the git repository.
- **"extraits" (footage) step**: skipped if clips are already there, unless explicitly requested (`--etapes …,extraits`,
  "RE-RECORD FOOTAGE" button in Settings). "REBUILD" (`--forcer`) no longer re-records them.
- **Shader survey** (`preparer.releve_shaders`, in the "pipelines" step, once per built executable): at startup
  the game creates 159 shaders that are absent from the `data.zip` packages (80 translatable, 72 of them compute, and the
  79 of the console's DLSS network) and writes them to `shaders/` ("shader inconnu"). The game is started windowed,
  without sound, with a separate save, up to its 600th frame; then `shaderc.py --nouveaux` and a second precompilation.
  Up to 1.0.1, recording the footage did this survey along the way (`e_extraits`): the 1.0.1 test without
  footage (`--sans-extraits`) therefore had 2,308 shaders, and the "known issue" note of 1.0.1 was wrong for
  a normal install.
- The launcher displays "The game opens for a few seconds…" during the survey (`cons_info_releve`).

## Fixes for GitHub issues #1 and #4 (2026-11-10, for 1.0.3)

- **#1, `--precompile` crash** (RTX 5070, driver 617.42: 0xC0000005 at around 83%, the driver's compiler crashes
  on one shader). `recomp_main --precompile` now does the work in a child process
  (`RECOMP_PRECOMPILE_ENFANT=1`, `precompile_travail`), which writes `+name` / `-name` around each shader in
  `precompile_en_cours.txt`. If the child crashes, the parent (`precompile_superviseur`) recompiles one by one the shaders
  that were in progress (`RECOMP_PRECOMPILE_SEULS`, `RECOMP_PRECOMPILE_FILS=1`, log `precompile_isolement.log`); the
  culprit is recorded in `shaders_exclus.txt` under the line `pilote <vendor:device> <version>`, then the
  precompilation resumes. For that driver only, an excluded shader is neither precompiled nor drawn (`get_shader` returns
  null: skipped draws instead of a crash). Crash not reproduced shader by shader: resume on a single thread.
  The parent writes `precompile_controle.log`. The launcher (PLAY) and `preparer.py` benefit from it without any change.
  Test: `RECOMP_PRECOMPILE_PLANTE=<name>` simulates the crash; shader isolated and excluded in under a second.
- **#4, install folder moved**: `manifest.txt` and `build/full/<module>/objs.txt` contain absolute
  paths (fullbuild.py), and the steps are skipped after a move (the signature only records the name of the
  game dump). The loader falls back to `<root>\work\` for a missing image, and to `RECOMP_NUP` (passed by the
  launcher, `lanceur.cpp`) or to a `.nup` at the root for the game dump; `link.py` falls back to the folder of
  `objs.txt` for a missing object.
  Test: manifest pointing to `C:\AncienDossierSFR` → images and game dump found, 90 s of play with no missing shader.

## Checks before each version (`verif/verifier.py`, 2026-11-10)

The user's request: "we need rigor, and to make sure nothing breaks with each build on our side but
potentially on other people's machines too". All the tests done by hand for 1.0.1 and 1.0.2 are now in
`verif/verifier.py` (see the documentation at the top of the file):

- `rapide` (≈ 5 min, game not rebuilt): consistent versions (VERSION, lanceur.h, lanceur.rc, resource and date of
  lanceur.exe, CHANGELOG, README); all the .py files; runtime compiled and linked (test executable outside build/full);
  launcher compiled without warnings; repository export; package (licenses, footage, slimmed tools, up-to-date sources,
  update = package without outils/); slimmed GCC (files of `verif/gcc_utilises.txt` present, imported DLLs
  present, Visual C++ runtime required by glslang reported); update from the latest published release with ITS OWN
  maj.py (only GitHub is simulated) and the steps that "UPDATE GAME" will redo; simulated driver crash (issue
  #1); moved install (issue #4).
- `complet` (≈ 50 min): in addition, a fresh install of the package in a folder WITH spaces (compiler copied into
  a test ProgramData) and a PATH without MSYS2, full build by preparer.py; shaders (2,388, GLSL and .meta
  identical to the reference tree); game for 150 s; game without `VK_EXT_graphics_pipeline_library` (`RECOMP_NO_GPL`, the
  case of GPUs that lack it); launcher (screenshot).
- The game tests have their own save and their own log, do not start if the game or the launcher is open, and
  stop if the player starts the game. Files derived from the game are deleted at the end (unless `--garder`).
- Report: `verif/rapports/<date>_<version>_<level>.md` (private, never exported). `verif/trace_gcc.py` regenerates
  `gcc_utilises.txt` after a change of GCC or of options.
- **Release procedure**: change `VERSION`, `lanceur.h` and `lanceur.rc`, the CHANGELOG (with "Fixed #n" for
  issues) and the package name in the README; `launcher/construire.py`; `verif/verifier.py complet` with no failure;
  `depot.py` in the clone, commit, push; `paquet.py`; `gh release create`; real test of the update from
  GitHub; message to the issues session (numbers fixed, version, rebuild or not).
- **First problem found by `complet`** (2026-11-10): the fresh build failed with a `MemoryError` during main.
  Memory sampled every 2 s: each fullbuild Python process holds ≈ 0.85 GB while g++ compiles its batch,
  cc1plus takes up to 1 GB; 15 jobs ≈ 28 GB, whereas this PC (31 GB of RAM, 8 GB of swap, programs open)
  had only 16 GB of free commit. `preparer.fils_selon_memoire` now caps the jobs at
  (min(available RAM, available commit) − 3 GB) / 2 GB, and writes it to preparation.log. fullbuild.py
  is not modified (otherwise everyone would recompile everything on update). Idea for later: read the images through
  memory mapping (shared between processes) rather than through a copy in each process.

## Faster build and low-end configurations: Clang (2026-11-11, for 1.0.3)

Requests from the user: reduce the build time (≈ 50 min for a player on a Ryzen 9 5950X, more than an hour on a
Ryzen 5 7600 with 32 GB, versus 10 to 25 min for the other Switch 2 recomps), then "faut vraiment optimiser la
recompilation pour les plus petites configs, et le temps de construction" (the recompilation really needs to be
optimised for the smallest configs, and so does the build time).

Comparison with the other projects (docs in their repositories): Hookshot and NX2navi (Zelda Ocarina of Time, 17.7 M
instructions, 295,000 functions) and DKB Recomp translate to C and compile with Clang at -O1, with -O2 reserved for hot
code (profile of a play session); their compiler takes 120 to 180 MB per 3 MB file. Star Fox: 51.3 M instructions
in main, three times as much code.

### Results (test copy: package with Clang tools, folder with spaces, without MSYS2; Ryzen 7 9700X)

| Configuration (restricted by a Job object: affinity and memory) | Compilations | Full build | Peak memory (all processes) |
|---|---|---|---|
| g++ -O2, the earlier 1.0.3 (16 threads, 16 GB free memory) | 7 then 3 | 66 min | ≈ 2 GB per task |
| clang -O1, 4 cores / 8 threads, 6 GB reported free | 7 | 25.7 min (recompiler step 1,534 s) | 2.41 GB (largest process 0.71 GB) |
| clang -O1, 6 cores / 12 threads, 8 GB reported free | 11 | ≈ 20 min (recompiler step ≈ 1,140 s) | not recorded |
| clang -O1, 8 cores / 16 threads | 15 | 16.7 min (recompiler step 997 s) | 4.10 GB |
| **clang -O2 (chosen setting)**, 8 cores / 16 threads | 15 | 21.6 min (recompiler step 1,292 s) | 4.11 GB (largest process 0.87 GB) |

The 9700X's cores are fast: a real low-end PC will be slower than these simulations, but in the same proportions.
Time per batch of main on 4 loaded cores (RECOMP_TEMPS): median 10.2 s, 90th percentile 11.7 s, maximum 68 s; the 20
slowest batches (almost all at the end of the module, 4 to 5 MB of C++) account for 7% of the time.

### What changed

- **Clang shipped and used by default**: same WinLibs release as GCC (16.2.0 r3), the variant with LLVM 23.1.3
  (`outils.py`, SHA-256 1f04e482…ba5f); GCC has not changed. `outils.GARDER_GCC` additionally keeps
  `bin/clang++.exe`, the closure of its DLLs (129 files, 206 MB: LLVM is in separate DLLs) and `lib/clang/23/include`;
  the package's gcc folder is ≈ 590 MB extracted, the full package 223 MB (≈ 150 MB before). Licences:
  `licences/LLVM-LICENSE.txt` (Apache 2.0 with LLVM exceptions), `z3-LICENSE.txt` (Z3 5.3.1, loaded by Clang). The
  project's `recomp/outils`: full WinLibs (`outils.py --complet`); `paquet.py` takes only the files that are needed.
- **Compiler choice** (`build.compilateur_genere`): clang++.exe if it sits next to the g++ that was found, otherwise
  g++; `RECOMP_CXX` forces it, `RECOMP_OPT` forces the level. -O2 by default for both (g++ flags unchanged: its already
  compiled objects remain valid). Measured game speed (CPU time per frame, frames 600 to 2400): g++ -O2 14.9 to
  15.6 ms, clang -O2 14.1 to 14.2 ms, clang -O1 16.6 to 16.9 ms: -O1 costs ≈ 17% of CPU in game for 5 min of build
  time saved once; the other recomps make up for it with a profile (-O2 on hot code). The runtime and the link stay
  with g++ (same ABI).
- **`clang_compat.h`** (included with `-include`, clang only): `[[clang::musttail]]` requires the callee to have the
  caller's signature; `rt_tailcall(ctx, cible)` becomes `rt_tailjump(ctx)` with the target in `ctx->pad`. The generated
  text is the same for both compilers.
- **Per-batch measurements** (6 batches of main, idle PC, 6 at a time): g++ -O2 17.6 s (≈ 1.3 GB, 2.5 GB for the
  largest); clang -O2 13.2 s; clang -O1 10.4 s, ≈ 180 MB (330 MB for the largest); clang -O0 2.8 s but objects three
  times larger. Profile of clang -O1 on one batch: parsing 21%, optimiser 42%, code generation 37%; no option gains
  more than 12% (`-mllvm -fast-isel`: −12%, objects +23%): -O1 kept as is.
- **Memory of the Python processes** (fullbuild.py, a64/): 993 MB → 167 MB per process for main.
  - module image mapped read-only (`mmap`, `Module.from_work`) instead of a 252 MB copy per process;
  - per-function containers created only at analysis time (`Function.oublier`, shared empty values): −140 MB;
  - cache of translated instructions flushed at 150,000 entries instead of 1.5 million (480 MB never returned to the
    system).
  The discovery of main goes from 43 s (5 processes, for lack of memory) to 17 s (11 processes).
- **Generation and compilation separated**: a few Python processes generate the batches (≈ 0.3 s each), the main
  process launches the compilers (`Compilations`); the module's last batch, the longest one, goes first.
  `preparer.fils_selon_memoire`: 0.4 GB per compilation with clang, 1.4 GB with g++, 2 GB kept in reserve;
  `fullbuild.processus_python`: 0.3 GB per Python process. `RECOMP_MEM_LIBRE_GO=n` simulates the free memory (tests).
- **Reproducible discovery**: every discovery task starts from the common list of functions (`_apply`), the split is
  fixed (64 tasks) and the results are taken in order. Before, the origin recorded in a function's comment (bl, b, ptr)
  depended on the order in which the results arrived: ≈ 6 batches recompiled for nothing on every rebuild. Now,
  regenerating all the code with no change recompiles no object (48 s with 15 compilations, 84 s with 6;
  `regeneration` check of `verif/verifier.py`).
- **Retry of a failed batch** (`Compilations.reprendre`): a batch whose compilation fails is recompiled on its own at
  the end; only a second failure stops the step. Seen during the 6-core simulation: clang crashed on batch 593 of main
  ("called-value-propagation" pass), which, rerun on its own, compiles in 8 s with 174 MB. Test:
  `RECOMP_ESSAI_ECHEC=<objet>`.
- **Install folder with square brackets** (issue #1, second case, 2026-11-11): `preparer.compter` passed the folder
  to `glob` without escaping it; in "Jeux [Switch 2]", 0 shaders counted: progress bar stuck at 35%, then "trop peu de
  shaders traduits" (too few shaders translated). `glob.escape` everywhere (counters, step signatures, extracts, bug
  report); the verifier now builds in "installation [neuve]" (spaces and square brackets).

### Validation

- Full `bench/run_all.py` with `RECOMP_CXX` = clang (-O1, runtime compiled by g++): results identical to g++
  (fuzz main FP/SIMD 245,624 PASS, integers 240,000, rare families 199,993 + 7 known REFBUG, saturating 384, func main
  4,670 PASS / 42 NOTBUILT / 88 NONCODE, rtld and subsdk3 all PASS).
- Generated code identical before and after the memory changes: no object recompiled apart from the batches whose
  origin comment already varied.
- `verifier.py rapide --seulement versions,python,paquet,outils`: package 223 MB, 737 used files present, imported
  DLLs all present.

### What remains

- **Update through the launcher**: `-update.zip` does not contain the tools, hence no Clang: these players stay on
  g++, regenerate the code (1 to 2 min) and recompile only a few batches. A fresh full package builds with Clang.
- **Lead for going further** (not done): compile at -O0 the code that the game never executes (profile of a play
  session, as Hookshot and NX2navi do), three times faster to compile; but -O0 objects are three times larger and the
  executable would exceed 2 GB: it would have to be split into several DLLs.

## Game memory: on-demand commit and windowed imports (2026-11-11, for 1.0.3)

Request from the user: "il va falloir optimiser très fortement la consommation de RAM et de VRAM" (RAM and VRAM usage
will have to be optimised very heavily). Issues #5 (black screen at the cutscene with 16 GB of RAM: imports refused,
-2) and #6 (AMD very slow, RAM full). On this 32 GB PC, test runs of the game failed as soon as the open programs left
less than ≈ 15 GB of available commit.

Measurements at frame 2400 (opening cutscene, 1440p windowed, `scratchpad/perf_jeu.py`):

| | In RAM | Committed | Game memory imported (locked) | Video |
|---|---|---|---|---|
| Before (1.0.2) | 12.5 GB | 14.9 GB | 9.3 GB (76 whole pools) | 2.1 GB |
| Now | 7.0 GB | 9.7 GB | 0.5 GB (17 windows) | 2.1 GB |

The game also reaches its 600th frame ≈ 5 s earlier (there are no longer 9 GB to lock in one go).

- **Where the memory came from**: the game reserves almost everything at once (MapPhysicalMemory: 10.4 GB in its
  first six seconds, including one 3 GB pool, two of 1 GB, two of 514 MB) and fills only part of it; everything was
  committed at reservation. Then, at the first compute dispatch using global memory, all the NVN pools were imported
  whole into Vulkan (`import_all_pools`): 9.3 GB locked in RAM.
- **On-demand commit** (`memory.cpp`: `mem_commit_lazy`, `mem_fault`, `mem_ensure`): MapPhysicalMemory and
  SetHeapSize now only record the range; its pages are committed in 2 MB blocks on first access (access violation
  caught by the handler in `host_main.cpp`, which retries the instruction), or ahead of time by `mem_ensure` when the
  range is handed to the Windows kernel or to the driver: IPC request buffers (`ipc.cpp`: ReadFile reads the romfs
  directly into the game's memory) and imported windows. `mem_valid` treats a page that has not been touched yet as
  valid. Two threads can fault on the same block at the same instant: the second one finds the block already committed
  and retries (first mistaken for an error: crash at 30 s). 64 KB blocks tried (`RECOMP_LAZY_BLOC_KO`): 0.6 GB less
  but 45 fps during loading; 2 MB kept. `RECOMP_EAGER_COMMIT=1`: old behaviour.
- **Windowed imports** (`vk_render.cpp`: `find_import`, `import_range`): a pool larger than 64 MB is imported in
  32 MB windows, on demand from draws, copies and compute dispatches; smaller ones are imported whole. Budget: 40% of
  the RAM (`RECOMP_IMPORT_MAX_MO`); beyond it, the windows unused for 2 s are released (`evict_import`), except those
  of compute dispatches. A refused import is retried only after one second (before: thousands of attempts per second,
  1 to 3 fps in issue #5). Vertex buffers are looked up with their size (one window must cover them).
- **Global memory of compute dispatches**: the ranges of a compute dispatch's buffers are imported before it, its
  uniform buffers and the start of its storage buffers are scanned (a 64-bit word that is a pool address causes its
  window to be imported; once per second and per buffer), and the shader records in a feedback buffer any address
  missing from its table (`gxl_miss` in `glsl.py`, `glob_retour`): its window is imported for the following compute
  dispatches. The table lists the windows of compute dispatches first. Change to `glsl.py`: the shaders are
  retranslated at the update.
- **Log**: a "frame N, memory: …" line every 600 frames (RAM, committed memory, game memory reserved and committed,
  imports, windows released, refusals). If Windows refuses a page, the game stops with code 4 (the launcher's "Mémoire
  insuffisante" (Not enough memory) message). Warning threshold at startup: 10 GB of available commit.
- **Tests** (test copy, Clang -O2): cutscene up to frame 2400 at 60 fps, 0 draws skipped, 0 shaders missing, correct
  screenshots (`RECOMP_SNAPSHOT_EVERY`); test with `RECOMP_IMPORT_MAX_MO=300` and `RECOMP_GLOB_RETOUR_SEUL=1`
  (neither pre-import nor scan): correct image, 3 windows released, no refusal.
- **Not tested yet**: beyond the opening cutscene (level changes: `pools_released_locked` with windows), the feedback
  buffer in real conditions (no address missed in these tests), an AMD card, a real 16 GB PC. The CPU time per frame
  could not be compared cleanly (PC short of available commit during the tests, and the intro's timeline shifted).
- **What memory remains** at frame 2400: ≈ 5.6 GB of game memory actually touched (including the texture data, also
  kept in video memory), ≈ 2 GB of video memory (counted by Windows in committed memory), ≈ 1.8 GB of baseline
  (driver, 2,388 precompiled shaders). Leads: return to Windows the pages of textures already sent to the GPU;
  video-memory copies of the buffers read by the GPU (what Hookshot and NX2navi do), probably necessary for AMD
  (issue #6).

## Updates without a rebuild: object keys, frozen batches, compiler kept (2026-11-11, for 1.0.3)

Request from the user: fix as early as possible everything that affects the build, so that the first players do not
have to rebuild their game at every update. Rule since 1.0.3: an update recompiles only the batches whose C++ text
really changes, and normally none.

**What invalidates an object.** An object's key (`build.cles_objet`) covers the compiler flags, the text of the batch
and the headers of the generated code (`cpu.h`, `simd.h`, plus `clang_compat.h` with Clang). So:

| Cause | Batches recompiled |
|---|---|
| one byte of `runtime/cpu.h`, `runtime/simd.h` or `runtime/clang_compat.h`, comments included | all |
| flags in `build.py`, `-O` level, change of compiler | all |
| text emitted by `a64/*.py` (translation, comments emitted into the C++) | those whose text changes |
| new line in `hooks.txt` | those that call the hooked function |
| a batch start moved in `lots.txt` | the two neighbouring batches |

Everything else (runtime, launcher, shaders, scripts) does not touch the objects. To replace a function imported by
the game, prefer `override_export` (runtime only) to a line in `hooks.txt`.

**Three defects found while preparing 1.0.3**, which would have made everything recompile on players' PCs:

1. *The install path was part of the key* (`-I…\recomp\runtime` in the flags): a moved or renamed folder recompiled
   everything. `cles_objet` now returns two keys: the current one, where this path is replaced by `<runtime>`, and the
   old one; `objet_a_jour` accepts both and rewrites the old one at the first build.
2. *The split into batches drifted.* Batches were cut as the functions went by (≈ 60,000 instructions each): one
   function discovered more or fewer shifted all the following batches of the module. `recomp/lots.txt` freezes the
   start address of the 902 batches (847 for main, 36 for sdk, 11, 5, 2 and 1 for the subsdks), with the split of
   versions 1.0.0 to 1.0.2; a batch is the set of functions whose address runs from its start to the start of the next
   one (`fullbuild.lots_figes`). `python fullbuild.py sdk subsdk0 subsdk1 subsdk2 subsdk3 main --figer-lots` writes it
   (discovery only, 33 s): never to be redone after a release. A frozen batch that has become empty is simply skipped.
3. *The update re-downloaded the compiler.* The GCC archive changed with Clang (new SHA-256 hash): the `maj.py` of
   1.0.2 would have downloaded it again (424 MB), `build.py` would have switched to Clang and changed all the flags.
   The `gcc` entry of `outils.py` now carries `acceptes` (the archive of versions 1.0.0 to 1.0.2): `outils.py` leaves
   it in place, `maj.outils_manquants` no longer asks for it. `outils.py --niveau` replaces it anyway;
   `preparer.compilateur_a_niveau` calls it when there are no objects to keep (fewer than 100 objects of main), so
   that a full build benefits from Clang. A failure (no network) leaves g++ in place.

On top of that comes the discovery of functions made reproducible (Clang section above): before, the origin comment
of a few functions changed from one build to the next.

**Verified.** By computation: an object compiled by 1.0.2 has a key that 1.0.3 accepts (same g++ flags, same
34,597 bytes of headers); the text generated by the 1.0.2 sources and by the current sources has the same 902
batches, identical except for the origin comment in 5 batches (this is the reproducibility defect of 1.0.2: a player
will therefore recompile about 5 batches, once). For real: the `maj.py` of 1.0.2 runs the new `outils.py`, which
keeps the compiler without downloading anything; on the test install, the regeneration with `lots.txt` and the new
keys keeps the 908 objects (0 recompiled, 91 s with 6 tasks).

**What the rebuild ("RECONSTRUIRE MAINTENANT" / REBUILD NOW, offered, never forced) does for a player on 1.0.2**: regeneration of the text and comparison
of the keys (1 to 5 min), about 5 batches recompiled by g++, runtime recompiled and link, 2,388 shaders retranslated
(`shaders/glsl.py` has changed). The "recompiler" (recompile) step is rerun as soon as one of its files changes
(`DEPENDANCES` in `preparer.py`, including `lots.txt`), but rerunning is not recompiling.

**Verifier.** The `maj` check now starts from the tools of the previous version (markers written by ITS OWN
`outils.py`, plus the markers of the current tree), lets `outils.py` run for real with `RECOMP_OUTILS_SANS_RESEAU=1`
(any download is an error) and compares `outils/` before and after. `regeneration` still checks "0 objects
recompiled". The test builds have their own `APPDATA`.

## Saves outside the build folder, backups (2026-11-11, for 1.0.3)

Request from the user: check that the saves are intact at every rebuild.

- **Location.** Up to 1.0.2: `recomp\build\full\save`, in the middle of the build files. Since 1.0.3:
  `%APPDATA%\SpaceAnimalsRecomp\save` (`svc_fs.cpp`, `save_root`). At the first launch, the files of the old folder are
  copied there (never moved, never overwritten if the new folder already contains some) and a note
  `SAVE MOVED - SAUVEGARDE DEPLACEE.txt` is left in the old one. If `%APPDATA%` is unusable, the old folder is still
  used. `RECOMP_SAVE_DIR` keeps priority (tests). `recomp_main --save-dir` prints the folder without launching the
  game; the opening of a save file is recorded in the log.
- **Backups** (`launcher/sauvegardes.py`): before every build (`preparer.py`) and every update (`maj.py`, starting
  with the version that follows 1.0.2), both locations are copied to
  `%APPDATA%\SpaceAnimalsRecomp\save_backups\<date>_<heure>_<raison>[_ancien]`, with their hash; a backup identical to
  the previous one is not made again, the last 10 are kept. Nothing is written in the save folders themselves, and a
  failed copy blocks nothing.
- **Verifier**: `sauvegardes` (carry-over to `%APPDATA%` identical, old folder intact, no overwriting,
  `RECOMP_SAVE_DIR` honoured, backups identical, without duplicates, bounded), always with test folders; `maj` places
  a test save at the old location and checks that it survives the update.

## PC memory exhausted: measurements, clean stop, warnings (2026-11-11, for 1.0.3)

Two of the user's play sessions stopped with code `0xC0000409`, with no line in the game's log. The Windows event log
(System, "Application Popup") gives the cause at the very same seconds: "dwm.exe : le processus est terminé, car il
est impossible d'allouer davantage de mémoire" (dwm.exe: the process was terminated because no more memory could be
allocated). It was the PC's commit (RAM + page file) that was full, not a rendering defect.

- **Measurements on this PC** (31 GB of RAM, fixed 8 GB page file, hence a 39.1 GB commit limit): 22 GB already
  committed without the game (340 processes, of which 15.6 GB private). The game commits 7.9 GB at frame 600, 12.06 GB
  after 3 min 30 (frame 10,800: 5.9 GB of game memory on first access, 3.4 GB of video memory, 1.5 GB of unreferenced
  images, the rest for the driver and the shaders). So the 10 GB figure announced until
  then was too low; the one to give players will be set at release, as a measured minimum (the next section shows
  spikes at 13 or 14 GB).
- **Who took the rest**: the first time, the build of the user's code graph (Graphify, 6 to 14 min, peak measured at
  7.8 GB: 98% of the graph is the compiler headers in `recomp/outils/gcc`); the second time, a comparison of generated
  text started 12 s earlier. Rule for tests: no job of more than 1 GB without a guard (refusal below 14 GB free, stop
  below 4 GB or if the game is launched), like `perf_jeu.py`.
- **Design flaw revealed**: with on-demand commit, a PC short of memory no longer refuses the game at startup, it
  refuses it a page in the middle of a play session. Four protections (`memory.cpp`, `engager`):
  1. at startup, the game records the available commit and warns below 13 GB; the launcher refuses the first click
     on JOUER (PLAY) below 13 GB (`memoire_faible`), a second click within 30 s launches anyway;
  2. a 256 MB margin is committed in advance (`mem_marge_init`; it takes no RAM as long as it is not touched) and
     returned to Windows at the first refusal;
  3. at the first refusal, the renderer is notified (`mem_pression`): at the next frame it destroys the unreferenced
     images and releases the import windows that are not used by the current frame; the faulting thread retries for
     5 s, the time for this memory to come back or for Windows to grow the page file;
  4. only after that does the game stop: one line in the log and code 4 (also for a refused runtime allocation,
     `std::set_new_handler`, and for `std::terminate` or `abort` when the available commit is exhausted); the launcher
     then shows "mémoire insuffisante" (not enough memory) instead of "le jeu s'est arrêté" (the game stopped).
- **`memory_saver` switch** (`recomp.ini`, `[memory]` section; `RECOMP_MEMORY_SAVER=0`, and the old
  `RECOMP_EAGER_COMMIT=1`): `false` brings back the behaviour of versions 1.0.0 to 1.0.2, that is, everything
  committed at reservation (`mem_commit_lazy`), pools imported whole, with no budget and no eviction, and all imported
  at the first compute dispatch using global memory (`import_all_pools`). It is the fallback for a player for whom the
  new memory management would cause a problem; the launcher keeps this line when it rewrites `recomp.ini`. The shaders
  are the same in both modes.
- **Leads for reducing further**: cap on unreferenced images (`UNREF_CAP`, 1.5 GB), texture pages returned to the
  system once they have been sent to the GPU, shaders created on demand rather than at startup.

## PlayStation and Switch Pro controllers, rumble (2026-11-11, for 1.0.3)

- **SDL3** (`input.cpp`): `SDL3.dll` is loaded dynamically (next to the executable, then `<root>\outils\sdl3`, then
  `<root>\recomp\outils\sdl3`) and recognises Xbox, PlayStation 3, 4 and 5, Switch Pro and Joy-Con controllers. Every
  connected controller drives player 1. Buttons are mapped by position (the bottom button of the controller is the
  console's B, the right one A, the left one Y, the top one X), as with XInput. Without `SDL3.dll`, or with
  `RECOMP_NO_SDL=1`, the first XInput controller is used, as before. The log records which library is used and each
  controller that is connected or disconnected.
- **Rumble**: the game calls `nn::hid::SendVibrationValue`, imported by main. It is replaced with `override_export`
  (runtime only, no object recompiled): byte 2 of the handle gives the side, the value carries two amplitudes and two
  frequencies (low band, high band). `host_set_vibration` keeps the last value of each side; `appliquer_vibrations`
  sends the low amplitude to the heavy motor and the high amplitude to the light motor (`SDL_RumbleGamepad`, resent
  every 150 ms with a 250 ms duration so that a rumble stops by itself if the game freezes; `XInputSetState` without
  SDL). Nothing rumbles while the window does not have the focus. The `hid` service answers commands 200
  (`GetVibrationDeviceInfo`) and 205 (`IsVibrationPermitted`).
- **Setting**: `vibration` in `recomp.ini` (0 to 100 %, section `[input]`), the "Vibrations" (Rumble) row of the
  launcher, `RECOMP_VIBRATION`. `RECOMP_INPUT_LOG=1` logs the first 20 values sent by the game.
- **HD Rumble**: the frequencies requested by the game are read but not rendered; SDL and XInput only drive two
  motors by their amplitude. Rendering them would need the haptic effects specific to each controller (DualSense,
  Joy-Con).
- **Not yet verified with a real PlayStation or Switch Pro controller.** The "CONTRÔLES" (CONTROLS) page of the
  launcher shows the Xbox and PlayStation mappings.

## Detailed logs, bug report, logs in English (2026-11-11, for 1.0.3)

- **Log header**: the first line of `recomp_run.log` (`journal_systeme`) and of `preparation.log`
  (`rapport.ligne_systeme`) gives the version, Windows, the processor (threads, AVX2), free RAM and available commit.
  The game then logs its settings and where each comes from, the graphics card, the display and its present modes,
  and every 600 frames one statistics line and one memory line.
- **`lanceur.log`** (root folder, 1 MB at most): launcher start, builds, games started with their settings, the
  game's exit code, reports created.
- **Bug report** (`launcher/rapport.py`, "RAPPORT DE BUG" (BUG REPORT) button): `SpaceAnimalsRecomp-bug-report.zip`
  in the root folder, with `report.txt` (system, graphics cards, state of the install, last errors), the logs and the
  settings. The install path becomes `<install>`; the user's folder, their name and the PC's name become `<user>`
  and `<pc>`. The player has a single file to attach to their issue.
- **Everything is in English** since 1.0.3: messages of the game, of the launcher (`lanceur.log`) and of the build
  scripts, and the errors the launcher shows during a build. The launcher's interface keeps its language (French or
  English). Code comments and development tools (`verif/`) remain in French.
- **Texts read back by scripts**, to change together: `frame N:`, `N skipped,`, `N missing shaders`,
  `unknown shader`, `fps` (`verifier.bilan_jeu`, `preparer.releve_shaders`); `batches compiled`, `round N`,
  `N functions`, `done` (`preparer.e_recompiler`); `shader survey: N created`; `copy found`, `image found`
  (`deplace` check); `[vk    ] GPU:`, `display `, `pipelines:` (`rapport.py`); `@info N shaders compiled in`
  (`precompile` check). The tokens `@etape`, `@ok`, `@saute`, `@progres`, `@info`, `@erreur`, `@fini` and the step
  names are a protocol between the scripts and the launcher: they do not change.
- **How the translation was done**: only strings changed. A check compares each file before and after: same number
  of lines, identical code outside strings, same `printf` formats in the same order, same escape sequences; for
  Python, the same syntax tree once strings are emptied. Neither `cpu.h`, nor `simd.h`, nor the text emitted by
  `a64/codegen.py` was touched (they would make the game recompile).

**Bug report anonymization, second pass (2026-11-12, issue #5; not published).** Nakata2021's report, public on GitHub,
showed the path of the player's game copy in `lanceur.log` (the `--copie "…"` argument of `preparer.py`): only the
install folder and the Windows profile were replaced. Checking it, a second leak: `lanceur.ini` (written in UTF-16 by
`WritePrivateProfileStringW`) was read as UTF-8, so its interleaved NUL characters kept every pattern from matching,
the `copie` key included. `rapport.py` now decodes UTF-16 and UTF-8 BOMs, replaces the copy's path (from
`lanceur.ini` and `RECOMP_NUP`, slashes either way), any absolute path ending in `.nup` (old copies in the game's
"copy found: … (the manifest says …)" line) and the copy's file name with `<copy>`, and any other absolute path with
`<drive>:\<path>` plus its extension, except under Windows, Program Files and ProgramData; `report.txt` gains a "Game
copy" line (drive, same drive as the install or not, spaces, non-ASCII characters, OneDrive, size; no path). New quick
check `rapport` (`verif/essai_rapport.py`): a fake install in a folder with spaces and parentheses, a UTF-16
`lanceur.ini`, logs full of traps, a fake profile, user and PC name; none of the 13 private names may remain in the zip
and 10 pieces must stay (Windows and ProgramData paths, the tokens). It fails on 1.0.3's `rapport.py` (20 failures)
and passes now; on the user's real logs, applied in memory, nothing private and no unmasked absolute path remains.

## Release procedure: additions for 1.0.3

To do on top of the procedure in the section "Checks before each release":

1. **"Does this release require recompiling?"** Compare with the last release: `runtime/cpu.h`, `runtime/simd.h`,
   `runtime/clang_compat.h`, `lots.txt`, `hooks.txt`, `a64/*.py`, the flags in `build.py`. The expected answer is no;
   otherwise write it at the top of the CHANGELOG and tell the issues session.
2. **Saves**: `verifier.py` passes `sauvegardes` and `maj` (test save intact after the update).
3. **English notes**: carry over to `recomp/DEV-NOTES.md` the sections of `recomp/README.md` that changed;
   `LISEZMOI.txt` and `README.txt` (`paquet.py`) change together.
4. **Logs**: any new message is written in English; if a text read back by a script changes, change the script.
5. **Memory**: a test of at least 10 min with `memory_saver = true`, then the start of the game with `false`.

## In-game memory spikes: the driver's compiler, and the tools to see it (2026-11-11, for 1.0.3)

Follow-up to the section "PC out of memory". Other programs did not explain everything: on this PC (15.6 GB of
available commit at launch), a test with nothing else in the background still stopped at about 2 minutes, the game
going from 11 to 13 or 14 GB committed in two seconds.

**What is established.** During these spikes, the process default heap goes from 0.6 to 2.6 GB in ≈ 2 s, in ≈ 20,000
blocks of 58 to 142 KB, then everything is freed. The allocating thread is a thread created by the NVIDIA driver
(`nvoglv64.dll`), 28 frames deep in `nvgpucomp64.dll`, its shader compiler: a few seconds after a pipeline has been
created by fast linking (0.06 ms on our side), the driver recompiles it in the background, and that recompilation
takes ≈ 2 GB for large shaders. The spike comes back at the same moments of the opening cinematic (around 115 s,
130 s, 160 s depending on the run), in 18 runs out of 19, including from one launch to the next. It already existed
in 1.0.2 and does not depend on `memory_saver`.

**What was ruled out, by test and not by reasoning** (each lead first seemed to explain the spike):

| Lead | Test | Result |
|---|---|---|
| saving `pipelines.cache` every minute | timings cross-checked, then save disabled | spike unchanged; the save costs ≈ 0.4 GB |
| pipeline libraries (fast linking) | `RECOMP_NO_GPL=1` | spike unchanged (compilation at the first draw) |
| our Vulkan allocations (render targets, textures, buffers) | `vkAllocateMemory` tracking | unchanged during the spike |
| our C++ allocations | `operator new` counted | 190 MB live during the spike |
| fiber and thread stacks | executable header, `CreateFiberEx` | 64 KB committed per fiber |
| large descriptor set rebound at every draw | bound once per recording | spike unchanged (removed) |
| texture-set writes one at a time | `RECOMP_TEX_WRITE_BATCH=1`: 7,109 writes in 148 calls | spike unchanged (not enabled) |
| optimisation of linked pipelines | `RECOMP_PIPE_NO_OPT=1` (`DISABLE_OPTIMIZATION`) | spike unchanged |

Lesson: I had announced the pipeline cache as the cause on a coincidence of timings. Since then, a cause is only
written here after a test that makes it disappear or a call stack that shows it.

**Tools added** (`RECOMP_MEM_MAP=1`, everything goes to the game log, every 600 frames and as soon as committed
memory has grown by 512 MB):

- committed-memory map (`mem_map_log`, `VirtualQuery`): private total by reservation size, largest reservations,
  reservations of 1 to 64 MB by size (the segments of a Windows heap are 16 MB);
- process heaps (`HeapSummary`): which one grows; the runtime's share (`operator new` counted in `host_main.cpp`,
  allocations by size class since the previous map);
- Vulkan allocations by kind (GPU memory, host-visible, imported) and by size;
- when the default heap has taken 512 MB since the previous map: busy blocks by size class with the start of their
  content (`tas_histogramme`), and call stacks of every thread that went through a heap function
  (`dump_thread_stacks`: the heap lock is held for 150 ms so that allocating threads stop on it).

**What was fixed along the way** (measured, independent of the driver's spike):

1. *Texture staging buffers*: one per uploaded texture, of its size, only freed 6 submissions later and unbounded
   within a recording. Now freed as soon as the GPU has finished (`free_done_staging`), 256 MB at most per
   recording (`borner_transit`).
2. *Cache of orphaned images* (`UNREF_CAP`, 1.5 GB): it is useful (1.3 GB of textures picked up again without a new
   upload in 100 s; at 256 MB, 14 % more uploads but 1 GB less video memory and committed memory). Its cap follows
   the PC's memory, read every second: 1.5 GB, 256 MB under 5 GB of available commit or when video memory exceeds
   85 % of its budget, emptied under 3 GB (import windows unused for 2 s are then released).
3. *Pipeline cache save*: every 10 minutes instead of every minute, and only with 8 GB available; still done when
   the game is closed.
4. Available commit is counted in binary GB everywhere.

`memory_saver = false` keeps the old behaviour for points 1 and 2.

**Measurements** (opening cinematic then training, A pressed every 2 s): outside spikes, 8.8 GB committed at 30 s
then 10.2 to 11.6 GB; a 5-minute test ran to the end (16,800 frames, 0 skipped draws, 60 fps median) with two dips
to 2.1 GB available, thanks to point 2. Breakdown at frame 6600: 5.6 GB of game memory, ≈ 2.3 GB of video memory (it
counts in committed memory), ≈ 1.5 GB of large runtime blocks, 0.26 GB of reserve, the rest for the driver.

**Video memory at level changes: no leak.** On the 5-minute test (cache capped at 256 MB most of the time):
2,150 MB at frame 2400, maximum 2,396 at frame 3600, 2,367 at frame 10800, then 1,820 MB after the training level
loaded (970 images freed in all), 2,029 at the end. The 3.3 GB seen before these fixes included 1.1 to 1.3 GB of
orphaned images.

**Textures kept twice.** On the console, a texture's data is used directly by the GPU; here it stays in game memory
after being uploaded to video memory. Measured (line "texture data kept in game memory" of the map): 1,337 MB for
377 textures at frame 5400, entirely in whole pages. Giving these pages back to Windows would therefore save
≈ 1.3 GB, but a released page comes back empty: we first need to know whether the game or the runtime reads them
again (the runtime re-hashes them when a texture object reuses the same address). Not in 1.0.3; to be done with
read monitoring (protected pages, access counting) on a long test.

**Does the driver keep its work from one launch to the next?** 100-second tests closed normally (`ESSAI_FERMER=1` in
`essai_long.py`: `WM_CLOSE`, exit code 0, `pipelines.cache` written on exit), heap sampled every 30 frames
(`RECOMP_MEM_MAP_FIN=120`). Fast linking, two launches in a row: same heap curve within 10 % (≈ 300 MB at 30 s,
490 at 70 s, 650 to 870 at 100 s) and the driver's compiler caught at work in both. Full pipelines
(`RECOMP_NO_GPL=1`), two launches in a row: same curve, `pipelines.cache` grown from 164 to 170 MB after the first,
and the compiler still caught once in the second. The large spike (after 113 s) could not be compared: it takes the
PC's available memory below the tests' guard.

**Not solved.** Preventing or moving the driver's recompilation. Leads: go through the large spike twice in a row
with a normal exit, on a PC that has the memory for it; try a full pipeline taken from the cache without
compilation (`FAIL_ON_PIPELINE_COMPILE_REQUIRED`) before fast linking; create, during the launcher's
precompilation, the pipelines already seen in previous games. This spike is also a lead for the stutter of issue
#7, the frame drops of issue #10 and the precompilation crash of issue #1. On this PC, tests can no longer go
through the spike safely while 24 GB are taken by other programs.

**Player-facing texts.** No memory requirement figure any more (launcher, `LISEZMOI.txt`, `README.txt`,
`recomp.ini`): it will be given at release as a measured minimum. The launcher's warning advises closing heavy
programs and letting Windows manage the page file; it was cut on screen after "Fermez d'a…" (one 400 px line) and
now fits on two lines (`texte_lignes`, checked by a capture with `LANCEUR_STATUT=memoire_faible`).

## GitHub issues #11 and #12: precompilation on AMD, black launcher window (2026-11-11, for 1.0.3)

**#12, black launcher window ("black box"), no hardware or version given.** One cause is established by test;
and the player confirmed it on 2026-11-11: with their screen set below 270 Hz, the 1.0.2 launcher displays ("This was
the problem. Lowered my monitor refresh and it fixed the problem.").

The launcher presents one frame every n screen refreshes, n = refresh rate / 60 rounded, to run at about 60 frames
per second. `IDXGISwapChain::Present` only accepts n = 1 to 4. On a screen of 270 Hz and more, n was 5 or more:
`Present` returned `DXGI_ERROR_INVALID_CALL` (0x887A0001) at every frame, the launcher drew into its buffer but
nothing reached the screen, and the loop spun freely (≈ 1,200 frames per second, one core busy). The computation is
the same in the published versions (1.0.0 to 1.0.2, read in the public repository). Test with a test launcher (code
from before the fix, simulated refresh rate, picture of the screen where the window is):

| Refresh rate | n | `Present` | Screen (pixel average / 255) |
|---|---|---|---|
| 165 Hz (this screen) | 3 | succeeded | 16.4 |
| 240 Hz simulated | 4 | succeeded | 16.2 |
| 300 Hz simulated | 5 | 0x887A0001 at every frame | 0.1 (black) |
| 360 Hz simulated | 6 | 0x887A0001 at every frame | 0.1 (black) |

Fix (`dessin.cpp`): n capped at 4 (90 frames per second at 360 Hz, 120 at 480 Hz; animations follow the clock, not
the frame count); if `Present` fails anyway, n goes back to 1 and the loop waits 15 ms. After the fix, 300, 360 and
500 Hz simulated: picture on screen (average 17), no failure.

Every display failure now leaves a line in `lanceur.log` (`jlog`, exported by `lanceur.h`), because this issue came
with no trace at all:

- at startup, `display: <adapter>, Direct3D 11.1, screen 165 Hz, one frame every 3 refresh(es)` (with `(software)`
  when no hardware Direct3D 11 device could be created);
- the failing step and its code when the display cannot be created (`display: … failed (0x…)`); the on-screen
  message is now bilingual (`affichage_indisponible`) and points to `lanceur.log`;
- `display: drawing failed (EndDraw 0x…)`, `display: Present failed (0x…)`, `display: ResizeBuffers failed`,
  `display: swap chain target not recreated` (this last case also leaves a black window).

Along the way: the title glow was drawn into its own bitmap in the middle of the frame in progress (nested
`BeginDraw`), which made the first frame fail (`EndDraw` 0x88990001, nothing visible). It is drawn before
`BeginDraw`.

Verification: `LANCEUR_HZ=<rate>` simulates the screen; the verifier's `launcher` check starts the test launcher at
360 Hz and rejects any display failure in its log (the `LANCEUR_CAPTURE` capture alone is not enough: it reads the
buffer, which is correct even when nothing reaches the screen). The launcher sources are not part of what the game
build reads (`DEPENDANCES` in `preparer.py`): this fix makes nothing rebuild.

For another black window, on a screen below 270 Hz, the 1.0.3 `lanceur.log` will give the cause.

**#11, crash during shader precompilation on AMD** (Radeon RX 6700 XT, Ryzen 5 7500F, 1.0.2). According to the
player's log as read by the issues session: recompilation, linking and shader translation succeeded, then
`pipelines` stops at `@progres 0.996`, with no `@erreur`. What the code says about that log: only the main thread
writes the progress, and `@progres 1.000` is written after all threads have finished and before `pipelines.cache`
is written. A log stopping below 1.000 therefore means the process died while the last shaders were being compiled
(about ten were left), not while writing the cache.

This is the case handled by the 1.0.3 supervisor (section "Fixes for GitHub issues #1 and #4"): the shaders in
progress at the time of the crash are recompiled one by one, the faulty one is excluded for this driver, otherwise
compilation resumes on a single thread, otherwise an error is reported with the crash code instead of a silent log.
Test of 2026-11-11 with the executable of the test installation (`scratchpad/lanceur_sync/essai_precompile.py`):
simulated crash on the last of the 2,388 shaders, so at the end of precompilation as for this player. Nine shaders
were in progress; the faulty one is isolated and excluded in under a second, precompilation finishes with 2,387
shaders, code 0; exclusion list then deleted, 2,388 shaders. **Limit: never tried on an AMD card, and the real crash
is not reproduced here; it is up to the player to confirm with 1.0.3.** Their first message (`@progres 0.951`,
third-party launcher) was very probably the same step, and not the recompilation as I first read it.

## Game memory: textures removed from RAM, shaders on demand, memory watch (2026-11-11, for 1.0.3)

Requests from the user on 2026-11-11: reduce memory use ("I have almost no VRAM use but a lot of RAM use"), then "we
want to avoid crashes as much as possible". Follow-up to the sections "Game memory" and "In-game memory spikes".

**Measurements** (opening cinematic, frame 5400, 96 s; `scratchpad/proto_tex/cmp_essais.py`):

| Run | Game RAM | Committed memory | Game space (0x7000000000) | Block 0x41dbff0000 |
|---|---|---|---|---|
| without the two savings | 7.2 to 8.0 GB | 10.3 to 10.9 GB | 6,185 MB | 921 MB |
| textures released | 5.8 GB | 9.1 GB | 4,322 MB | 922 MB |
| shaders on demand | 6.7 GB | 9.8 GB | 6,185 MB | 299 MB |
| both (default settings) | 4.8 to 5.7 GB | 8.5 to 9.3 GB | 4,322 MB | 272 to 301 MB |

A 36-minute game played by the user across several levels, with both: 4.0 to 5.4 GB of RAM, 7.7 to 9.5 GB committed
(11.4 at worst, a driver spike), 4.0 GB of available commit at the lowest on his PC, 0 skipped draws, 0 memory
refusals, 0.6 % of frames lost. His morning game without them: 12.06 GB committed and 8.0 GB of RAM in 3 min 30.

**1. Texture data given back to Windows** (`texture_release`, `memory.cpp`: `mem_release`; `vk_render.cpp`:
`tex_release`, `source_changed`). On the console a texture's data is used directly by the GPU; here it is copied to
video memory and the original stayed in game memory. After the upload, the whole pages of the source are written to a
temporary file (`%TEMP%\recomp_textures_<pid>.tmp`, `FILE_FLAG_DELETE_ON_CLOSE`: it disappears even if the game is
killed; leftovers of a power cut are deleted at the next start), then decommitted. After that:

- *read* (by the game: 863 times in 36 minutes, 54 MB; by the runtime before a re-upload or a hash): `mem_fault` reads
  the pages back from the file and commits them again before resuming the instruction, page by page;
- *write*, whether the texture still has a game object or not: same restore, then the write (`Rendu::vivant`,
  maintained by `ref_image` and `texture_released`, now only feeds the log counters);
- *before a system call or a Vulkan import* (`mem_ensure`): the range is restored; pages under an import are never
  released (the driver locks them);
- *new texture object on an existing image*: if the released pages were never touched (`mem_released_intact`, release
  number), the content is unchanged by construction; only the bytes outside whole pages are compared (`edge_hash`),
  nothing is read back (12,646 times in 36 minutes).

The file takes what the temp folder's disk has free beyond 4 GB, 6 GB at most; under 5 GB free at start, or under
2 GB during play, nothing more is released (`mem_release_actif`). Measured: 2.2 GB of file after 5 minutes, 3.8 GB
after 36 minutes; 0.9 s of writing in 5 minutes (≈ 0.3 ms per MB, on the render thread).

*Flaw fixed the same day.* The first version restored 64 KB of old content before any write (piece committed, then
copied). During his 36-minute game, the game rewrote 13.9 GB of released data, from four threads at once (225,072
restores): another thread could write into the piece between its commit and the copy, and the copy overwrote its new
data with the old. The user reported rare black artifacts in smoke and explosion effects; nothing establishes that
this was the cause. Since then: no copy at all into memory the game is rewriting (ranges dropped: 98 to 100 in 5
minutes, 580 MB, 44 to 66 ms of restoring instead of 268), and page-by-page restore for the rest. Frames lost over 5
minutes: 2.6 % after, 2.4 % before.

*Second flaw, fixed the same day (5 pm): the dropped ranges.* Between 2 pm and 5 pm, a write into the data of a
texture with no object dropped the whole range, on the assumption that the game was reusing that memory. During his
39-minute game (`partie_utilisateur_2`), the user saw large opaque black rectangles in place of the smoke of a big
explosion, and black debris (captures of the game window: `captures_partie.py`). What the log and the tests establish:

- a texture with no object is not free memory: the game destroys and recreates its texture objects on data left in
  place (17,671 recreations without reading in 39 minutes);
- the game moves texture data inside its memory: one function reads the old place (`main+0xbb74b10`), another writes
  the new one (`main+0xbb74e60`, which writes the last 8 bytes first). With the drop, the first write emptied the
  range and the rest of the copy read zeros;
- measured with the drop removed (`jeu_auto_1`, 7 minutes of the Corneria mission played unattended): 579 reads
  (36.2 MB) of data of which another part of the same object-less range had just been rewritten. These are exactly the
  bytes the drop turned into zeros (counter `read back after a partial rewrite`).

Fix: no drop any more. Every write first restores the content, page by page, in 64 KB pieces. Cost measured over
those 7 minutes: 61,090 restores on write (3.8 GB), 4.3 s in total, 60 fps median, 0 skipped draws. `RECOMP_TEX_DROP=1`
brings the drop back (comparison). **Not established**: that the black rectangles the user saw were these textures.
The same mission replayed with the drop (`jeu_auto_ancien`) shows no black rectangle on Corneria; the defect was seen
in a later level. To be confirmed by a game played by the user. His first game of the day (the version before 2 pm)
already showed rare black artifacts: the window between the commit of the 64 KB piece and its copy let another thread
read zeros there; restoring page by page reduced it to under a microsecond.

*Limits.* Between the commit of a page and its copy (under a microsecond), another thread that accesses it without
faulting reads zeros or sees its write overwritten; closing that needs file views (address space made of
placeholders). On a PC where
Windows manages the page file, this cold data already went to the page file: the real gain there is smaller than on a
PC with a fixed page file.

**2. Shaders on demand** (`shaders_on_demand`, `ensure_init`). At start the game created the libraries of all 2,388
shaders; it uses 127 of them in 96 s, 224 in 5 minutes, 560 pipelines in 36 minutes. When `pipelines.cache` is complete
for this GPU, this driver, these shaders and this executable (`pipelines_a_jour`: the signature in `pipelines.ok`,
written by `--precompile`), nothing is created at start: each library is created at its first draw, from the cache.
Gain: 0.75 GB at the first frame (3.64 → 2.89 GB committed), 0.62 GB at 96 s; it shrinks as shaders get used. Without
a complete cache (game started without the launcher, driver changed), everything is created at start as before. A
shader that takes more than 50 ms to prepare at first use is written to the log (`lent_au_premier_usage`).

**3. PC memory watch** (`mem_veille_init`). The driver's compiler takes 2 to 3 GB in two seconds inside our process;
if Windows refuses that memory, it crashes without a message and the game with it (the two stops of the morning). The
protections in `engager` only served at the first refusal made to the game itself, and the memory state was only read
by the renderer once a second. A thread now reads the available commit every 50 ms: under 2 GB, it releases the
256 MB reserve and warns the renderer, which destroys orphaned images at the next frame (up to 1.5 GB) and releases
unused import windows. `RECOMP_VEILLE_GO=n`: other threshold (tests). Not tried in real conditions: no run has gone
under 2 GB since.

**Settings** (`recomp.ini`, `[memory]` section): `texture_release` and `shaders_on_demand`, `true` by default, no
effect if `memory_saver = false` (everything then goes back to 1.0.2 behaviour). `RECOMP_TEX_RELEASE`,
`RECOMP_SHADERS_ON_DEMAND` for tests. A `recomp.ini` from a previous version gets the settings added since appended at
its end, with their explanation; its lines are not touched (`load_file`).

**Tests** (test copy, `scratchpad/longs/`): `int_sans` and `int3_defaut` (100 s, switches off then default: same
pictures, −1.7 GB committed); `int4_5min` (5 minutes, normal exit, 0 skipped draws); `partie_utilisateur_1` (36 minutes
played by the user, before the flaw was fixed); precompilation with a simulated crash unchanged;
`partie_utilisateur_2` (39 minutes, with the drop: black rectangles); `restaure_1` (200 s, drop removed); `jeu_auto_1`
and `jeu_auto_ancien` (mission played unattended, without then with the drop). Log: lines `texture data released: …
MB now`, `restored: … write faults on unused textures`, `read back after a partial rewrite`, `shader libraries created
at first use so far`.

*Playing a mission without a player* (found on 2026-11-11): `essai_long.py` with `ESSAI_SAUVEGARDE=<folder>` pointing
to a COPY of a save whose campaign is finished. The automatic A press goes through the results, starts a new
single-player campaign and fires during the Corneria mission, which is on rails: it reaches the boss and the mission
report in 6 minutes. It is the only automatic test that covers real gameplay (texture streaming, explosions); the
opening cinematic does not trigger the texture moves (counter at 0 in 200 s).

**Lead noted for a later version** (the user's request: a garbage collector): hook the engine into the game's
allocation functions to know which blocks are free in its reserves after a level is unloaded, and give their pages
back to Windows. Gain unknown: first measure the free share of the 5.6 to 7.3 GB of game memory.

## AMD cards: shader shape, protected precompilation, tests on the integrated card (2026-11-11, for 1.0.3)

Request from the user: "have you been able to improve support for AMD cards?". Until now nothing could be tried on
AMD. This PC nevertheless has an AMD card that Vulkan sees: the integrated card of the Ryzen 7 9700X ("AMD Radeon(TM)
Graphics", AMD driver 26.3.1). `RECOMP_GPU=<part of the name>` selects it instead of the discrete card (`init`,
`GPU available:` lines in the log); `scratchpad/integration/essai_amd.py` precompiles the shaders on it while putting
aside the usual card's caches.

**What the AMD card showed with the 1.0.2 shaders** (native 1080p): title screen at 30 frames per second with a large
gray area instead of the logo; 3D scenes at 0.1 frame per second, wrong picture (white areas, checkerboard). This is
the profile of issues #6 (RX 7800 XT: 9.5 to 12 then 1.5 fps) and #7 (RX 7900 XTX: 18 to 23 then 5.6 fps).

**Cause established by test: the shape of the translated shaders.** `glsl.py` wrote every shader as a dispatch loop,
`while (true) { switch (pc) { case N: … pc = M; continue; … } }`. NVIDIA's compiler recovers the real control flow
behind the switch; AMD's does not, and every pixel ran the loop and the switch. Shaders are now written as a chain of
guarded blocks (`en_chaine`): `if (pc == N) do { … pc = M; break; … } while (false);`, in address order. With no
backward jump and no computed jump (1,953 shaders out of 2,388), a single pass is enough: no loop and no switch left.
Otherwise (435 shaders) the chain is repeated, a backward jump taking effect at the next pass.
`RECOMP_SHADER_SWITCH=1` gives the old shape back.

| Measurement | Old shape | Chain |
|---|---|---|
| AMD integrated, 1080p, title screen | 30 fps | 35 fps |
| AMD integrated, 1080p, 3D scenes of the cinematic | 0.1 fps | 2.5 to 13 fps |
| AMD, compiling the 2,387 shaders (empty cache) | over 4 min | 53 s |
| NVIDIA, precompilation (empty cache) | 26 s | 27 s |
| NVIDIA, 100 s of play: frames lost out of ≈ 4,700 | 122 | 129 |
| NVIDIA, committed memory at 96 s | 9.26 GB | 9.05 GB |

On NVIDIA the snapshots show the same scenes, correctly rendered. The modified translator produces, byte for byte, the
2,388 GLSL files that were tested (first obtained by a text rewrite, `scratchpad/…/chaine.py`). Never tried on a
discrete AMD card: the gain is expected there but not measured.

**How to read these figures** (the user's reminder): the integrated card is very weak. Its 2.5 to 13 fps are its own
limit, not the fix's. What carries over to the players' cards is the ratio (25 to 130 times more frames in 3D scenes),
not the figure: their dedicated cards were at 1.5 and 5.6 fps with the old shaders, where this one was at 0.1. Nothing
is measured on a dedicated card; do not quote 2.5 to 13 fps to players.

**Image defects on AMD: two causes, found and fixed on the evening of 2026-11-11** (the user's request: "this has to be
fixed"). The defects noted in the afternoon (black bars of the cinematic shown gray, "white patches", gray area
instead of the title-screen logo, doubled subtitles) were a single one; the user reported a second one during the
search: "a mesh shows on more or less all textures and text".

1. *Black shown as mid gray.* The gray was exactly 188 in sRGB, that is 0.5 linear: the neutral value that
   `image_to_general` puts in a new image. The end-of-chain shader (`fxaa_luma`, fragment `00918579fe4c058f`) runs the
   color through a 64³ 3D table (`scene_lut_generation.comp.glsl`, compute `434a7989da7958c5`, run again at every
   grading change). Table read back on AMD (`RECOMP_TEX3D_DUMP`): 2,944 to 3,072 cells still at (0.5 0.5 0.5 1), at
   x 0..47, y 0..7, z 0..7, that is the first six work groups of the compute, the corner of the dark colors. Cause:
   no barrier after the neutral clear (`vkCmdClearColorImage`). So nothing ordered the clear and the compute that
   writes the image in the same submission; the AMD driver let the clear finish after the first writes and covered
   them. NVIDIA executes in order. Fix: `barrier_all()` after that clear (and after the one of the dummy images).
   After: 0 neutral cell, cell (0, 0, 0) at 0, black fades and bars, title screen without a gray area, no more
   "white patches".
2. *The mesh.* At full resolution (`RECOMP_SNAPSHOT_FULL`), the outline and the diagonal of each letter's rectangle
   stand out, by 2×2 pixel squares. The game's fragment shaders compute their screen derivatives by exchanging a value
   with the neighbouring pixel of the same square (`SHFL.BFLY` 1 or 2), then subtracting it according to the pixel's
   lane (`FSWZADD`): 295 shaders, 3,658 exchanges. The translator wrote this with Vulkan subgroups
   (`subgroupShuffleXor`, `gl_SubgroupInvocationID & 3`). On NVIDIA the subgroup of a fragment shader follows the
   squares, helper pixels included; on AMD a helper pixel (outside the triangle) is not an active lane, and the value
   exchanged at the edge of every triangle is undefined. Measured on NVIDIA with two probe shaders: neighbour "1" is
   at x ± 1, neighbour "2" at y ± 1, the lane is parity(x) | parity(y) << 1. New form (`glsl.py`, `QUAD_AIDES`):
   neighbour = v ± `dFdxFine(v)` or v ± `dFdyFine(v)` depending on the pixel's parity, lane from the parity.
   Equivalence probe on NVIDIA (title text): 0 pixel with a different value, 0 different lane. On AMD: no more mesh.
   `RECOMP_SHADER_QUAD_SUBGROUP=1` at translation time brings the old form back. (This removed the mesh on text.)
3. *The mesh left on 3D objects* (reported by the user after point 2: "on AMD the meshes are still there on
   textures"). 251 of these shaders also make the pixels vote (`VOTE.ALL` → `subgroupAll`) before skipping a block:
   on the console, if a single pixel of the group needs the block, all of them run it, helper pixels included, so
   that the level of detail of the textures read in the block stays right. On AMD a helper pixel does not vote and
   follows its own path: at the edge of every triangle, its neighbours' coordinates were not computed, and the edges
   stood out as dotted lines (pedestal of General Pepper's room, Arwing hull). I had first written that these votes
   had no consequence: that was wrong. Fix: `VK_KHR_shader_quad_control`, offered by both drivers. The 295 fragment
   shaders that vote or exchange are translated with `layout(full_quads) in;` (helper pixels take part in subgroup
   operations) and `layout(quad_derivatives) in;` (`glsl.py`, `QUAD_CONTROL`). The engine enables the extension when
   the driver offers it, except on NVIDIA where subgroups already follow the quads and the rendering is validated
   without it; when it is not enabled, it removes these marks from the SPIR-V at load time
   (`spirv_sans_quad_control`: capability 5087, extension, execution modes 5088 and 5089), which gives the previous
   module back. `RECOMP_QUAD_CONTROL=0` or `1` forces either; `RECOMP_SHADER_NO_QUAD_CONTROL=1` translates without
   the marks. After: pedestal and hull identical to NVIDIA on full-resolution captures (`amd_qc4`, `nv_plein`). A
   driver without this extension (old AMD driver, Intel not tried) keeps the defect of point 3.
4. *Compute: groups of 32 lanes.* Six compute shaders (among them `terrain.clutter_generate` and
   `terrain.clutter_cull`) vote, count and exchange between the 32 lanes of a console "warp", with 32-bit masks.
   NVIDIA has subgroups of 32; AMD of 64 by default, 32 to 64 allowed in compute. The engine requires 32
   (`VkPipelineShaderStageRequiredSubgroupSizeCreateInfo`, `Vk::sg32`, `RECOMP_NO_SG32=1` to compare) when the card
   takes another size by default. **Not verified by the picture**: these computes are mostly used in missions (grass
   and rocks of the terrain), which the integrated card does not reach in a reasonable time; only checked that
   precompilation and the cinematic pass with it.

*Hypotheses ruled out by test*, not to be taken up again: minimum, maximum and saturate letting a NaN through on AMD
(shaders retranslated with safe versions: picture unchanged, change removed); automatic texture level of detail
inside conditional code (level 0 forced: unchanged); `gl_FragCoord.w` of helper pixels (replaced by 1: unchanged);
D24S8 depth format missing on AMD (the game uses formats 52 and 54, present); the table's sampler (clamp to edge,
linear: correct).

*Method that worked*: `RECOMP_RT_SNAPSHOT=N` to find the pass where the defect is born, `RECOMP_VK_DEBUG=N` (which now
writes the shader hashes of every draw), then shaders modified by hand in the test game's cache with a marker color
(`essai_glsl*.py` scripts of the scratch folder; tests on the bits so that no compiler can remove them). New
diagnostics: `RECOMP_TEX3D_DUMP=N` (raw content of 3D textures), `RECOMP_SNAPSHOT_FULL=1` (snapshots not reduced: the
mesh was invisible on half-size snapshots), `RECOMP_3D_LOG=1` (who writes into 3D textures).

What remains true: nothing has been tried on a dedicated AMD card, and the giant shader below is excluded on AMD.

**The game's biggest shader** (compute `f35f4f42e2496a38`, 2.7 MB of SPIR-V, 711 blocks, 18,844 lines of GLSL): AMD's
compiler goes beyond 11.5 GB of memory in 14 to 36 s, whatever the shape (switch, 711 functions with global registers,
functions marked DontInline, chain). NVIDIA's compiles it in 9 s with 0.8 GB. On a loaded 32 GB PC, this is the
0xC0000005 crash of issue #11: its log stops at `@progres 0.951` then `0.996` because only the main thread writes the
progress. This shader is used neither in the opening cinematic nor in training (5 minutes with it excluded: never
requested); so it is not what causes the NVIDIA driver's 2 GB spike.

**Protected precompilation** (`precompile_enfant`, `precompile_superviseur`). The supervisor watches the compiler
process's memory ten times a second: beyond the cap (8 GB for a single shader, 16 GB for all threads together;
`RECOMP_PRECOMPILE_MAX_MO` for tests), or when the PC has less than 2 GB of available commit, it stops it before the
compiler crashes. The shaders in progress are then recompiled one by one under the single-shader cap; the one that
exceeds it is excluded for this driver (`shaders_exclus.txt`, "its compiler needs too much memory") and precompilation
resumes. If the PC is short of memory even without the compiler: clear error ("close other programs"), no shader
excluded. Test on the AMD driver, cap at 8 GB: stopped at 7.8 GB after 31 s, shader isolated and excluded, restart,
2,387 shaders ready, 64 s in all, 7.4 GB free at the lowest. On NVIDIA: simulated crash isolated as before, normal
precompilation unchanged.

**Seen along the way, to be checked**: with `native_resolution = false` ("Like the console"), the picture stayed gray
during a test on AMD: the compute shader `059b307b6448e8a1`, created by the game and never translated, was missing
(`draw skipped (missing compute shader)`). Not yet tried on NVIDIA with that setting.

## Forced rebuild after an update, uninstall (2026-11-11, for 1.0.3)

Requests from the user: "when we publish an update that requires a rebuild, it must be forced" and "add simpler
cleanup routines for uninstalling".

**Change of the evening of 2026-11-11: the rebuild is offered, no longer forced.** The user's last request: "I want you
to leave the player the choice to rebuild the game or not when we update elements that require it, with a mention:
some improvements require rebuilding the game". What holds now:

- the launcher still detects the steps to redo (point 1 below), but the main button stays PLAY and starts the current
  game; the home screen shows "Some improvements require rebuilding the game." and the link "REBUILD NOW ›"
  (`Z_MAJ_JEU`, only the changed steps);
- the question at the first opening of a new version (point 2) carries that mention; "no" lets the player play;
- the executable no longer refuses to start (point 3): `version_du_jeu_a_jour` only writes "some improvements require
  rebuilding the game" in the game's log, which a bug report will show. No more exit code 5, no more
  `RECOMP_NO_VERSION_CHECK` nor `RECOMP_SANS_DIALOGUE`.

Consequence to keep in mind when following issues: a player can run a game older than their launcher. The first
useful line of their `recomp_run.log` says so. A game built by 1.0.2 keeps its saves in `recomp\build\full\save` as
long as it is not rebuilt.

Test: `verif/essai_choix_maj.py`, 24 checks (decline: nothing starts, the rebuild stays offered); capture of the home
screen in that state checked by eye. What follows describes the first version (forced rebuild); points 1 and 2 remain
true for the detection and the question.

Two consequences of the choice, handled the same evening:

- *Launcher 1.0.3 with a game built by 1.0.2.* This case did not exist while the rebuild was forced. Checked by
  reading the 1.0.2 sources (update archive kept by the verifier), not by a run with a real 1.0.2 executable:
  `--precompile` already exists, unknown `recomp.ini` keys (`memory_saver`, `texture_release`…) are logged and
  ignored, `RECOMP_VOLUME` is the same, and the launcher starts the game even if precompiling fails. Moving the saves
  to `%APPDATA%` is done by the 1.0.3 executable at its first start (copy, the old folder stays): nothing moves the
  saves of a game left on 1.0.2.
- *Rebuild cancelled midway.* `link.py` wrote `recomp_main.exe` directly: the linker empties the file as soon as it
  opens it, so cancelling during the link left an empty or truncated executable, with a PLAY button that is now
  active. `link.py` now writes `recomp_main.part.exe` and puts it in place in one go (`os.replace`). Test on the test
  install (process tree killed the way the launcher's cancel does it): stop at the opening of the file (0 bytes), in
  the middle of the write (841 MB out of 855) and after the write before the move: the previous executable keeps the
  same SHA-256 each time. The partial file stays on disk until the next link, which deletes it. Cancelling during the
  shader step leaves a mix of old and new `.spv`, which the 1.0.3 executable accepts (it strips the `quad_control`
  marks itself when the driver does not take them).

**Forced rebuild (first version).** Three locks, from the widest to the narrowest:

1. *Step signatures*: `preparer.py --a-refaire --copie <copy>` writes `@a_refaire recompiler,lier,…` (the steps whose
   signature changed: code they depend on, game copy) and does nothing else (0.2 s). The launcher asks at every start
   (`verifier_reconstruction`, `WM_REFAIRE` message): if a step is left to redo, the game is "to update", the main
   button becomes UPDATE GAME and starts the build, never the game. Until then only the version number
   (`.preparation\version.ok` ≠ `recomp\VERSION`) made the game obsolete: sources changed without a new number let the
   old executable run.
2. *Question to the player*: the first time a new launcher version is opened (`version_vue` in `lanceur.ini`; update
   installed by `maj.py`, or package replaced by hand), if the game was built by another version, the launcher offers
   to update it right away (`maj_jeu_question`). "No": nothing starts, the button stays UPDATE GAME and the game does
   not start before that. Only the steps that changed are redone. (The first version of this point started the update
   on its own; the user asked the same day to leave the choice.)
3. *Executable*: `recomp_main.exe` refuses to start when `version.ok` and `VERSION` both exist and differ
   (`version_du_jeu_a_jour`, `host_main.cpp`: message, exit code 5). The launcher never starts such a game; this closes
   the double-click door. Exemptions: `RECOMP_CONSTRUCTION` (set by `preparer.py`, which starts the game during the
   build, before it has written the version), `RECOMP_NO_VERSION_CHECK=1` (tests), missing file (executable outside an
   installation). `RECOMP_SANS_DIALOGUE=1` removes the message box (tests).

**Package updates are never installed on their own** (the user's request: "do not make launcher updates mandatory,
put a prompt that leaves the choice"). When `maj.py --verifier` finds a newer version, the launcher asks
(`WM_MAJ_DISPO`, `maj_question`): "yes" installs it; "no" is remembered for that version (`maj_refusee` in
`lanceur.ini`) and the "UPDATE … AVAILABLE" banner stays there for later. Since the evening of 2026-11-11 nothing is forced any more:
neither installing an update, nor the game rebuild it asks for. The two questions never show on top of each other: if a question
is already on screen, the new-version one waits for its turn (`MINUTEUR_MAJ`). Test: `verif/essai_choix_maj.py`
(throwaway fake package, real launcher without test hooks, real dialog boxes that the script answers yes or no: 24
checks), wired into the verifier's `launcher` check.

Tests: in the test installation, untouched sources → "game ready", PLAY button; one line appended to
`runtime/os/settings.cpp` → `game to update before playing, steps to redo: lier`, UPDATE GAME button
(`scratchpad/integration/essai_lanceur_refaire.py`). Version mark changed to 1.0.2 → the game exits with code 5.

**Uninstall.** `recomp/launcher/desinstaller.py` removes everything the package wrote on the PC:

| Item | Location |
|---|---|
| built game, shaders, logs | `recomp\build` |
| generated C++ code | `recomp\out` |
| files extracted from the game copy | `extracted`, `work` |
| compiler copy | `%ProgramData%\StarFoxRecomp` |
| temporary file of a game interrupted by a power cut | `%TEMP%\recomp_textures_*.tmp` |
| the package | the installation folder |
| saves and their backups | `%APPDATA%\SpaceAnimalsRecomp`, only with `--sauvegardes` |

- `--lister` (nothing is deleted), `--nettoyer` (frees the space: built game, generated code, extracted files,
  compiler copy; the launcher, `recomp.ini` and the saves stay), `--desinstaller` (everything).
- Never deleted: the player's game copy (`.nup`, `.nsp`, `.xci`, `.nsz`), even when it sits in the installation
  folder; that folder then stays, emptied of the rest.
- Before any deletion: backup of the saves (`sauvegardes.secours`), and a save left in `recomp\build\full\save` (up to
  1.0.2) is moved to `%APPDATA%\SpaceAnimalsRecomp\save`.
- Refused in a source folder (`.git`, `recomp\launcher\lanceur.cpp`, `recomp\verif`, `recomp\depot`) and when the game
  or the launcher of that installation is running.
- The package's Python cannot delete itself: PowerShell finishes after it exits, and only touches folders of the
  installation (the script may also be run by the system Python).
- In the launcher: UNINSTALL button on the CONSTRUCTION page (installed package only), two questions (the second one
  about the saves, "no" by default), then the launcher closes. Without the launcher: `uninstall.bat` at the root of
  the package.
- Log: `%TEMP%\SpaceAnimalsRecomp-uninstall.log`.

Verification: `desinstaller` check (`verif/essai_desinstaller.py`, 7 scenarios on fake installations with test
`APPDATA`, `ProgramData` and `TEMP`); the `paquet` check requires `desinstaller.py` and `uninstall.bat`.

## The game's watchdog: counter stopped during a long compilation (issue #13, 2026-11-11, for 1.0.3)

**The report.** RX 6800 XT, package 1.0.2: black window at startup, then the game stops. In `recomp_run.log`: pipeline
cache loaded at 4.7 s, nothing more, then at 78.4 s "vwatchdog.c(98): error: game-0-watchdog: System vgame_sim appears
dead: last reported in 74282 ms ago", `svcBreak` from `nn::diag::detail::Abort` and PANIC.

**The cause.** The game's engine has its own watchdog: if its simulation gives no sign of life for about 74 s, it
stops the game. On the console nothing blocks for that long. Here, the first Vulkan initialization prepares the shaders
(`warm_up`) while the simulation waits; on NVIDIA that is one to two seconds from the cache, on AMD much more (15.2 s
on the 7900 XTX of issue #7 with a complete cache), and a real compilation takes minutes. Past 74 s the game kills
itself. This is not a driver crash.

**Reproduced** on NVIDIA with `RECOMP_STALL_TEST=90` (simulated 90 s stall at the same place) and
`RECOMP_NO_CLOCK_PAUSE=1`: stop at 77.4 s with the same message ("last reported in 74548 ms ago"), same stack.

**The fix** (`runtime/runtime.cpp`, `rt_stall_begin` / `rt_stall_end`; `vk_render.cpp`, struct `Blocage`). The watchdog
measures time with the guest counter (`rt_cntvct`). While the driver creates a pipeline or a shader library, and
during the whole startup preparation, this counter advances normally for 5 s, then stops; at the end of the stall it
resumes from where it stopped. For the game, a stall therefore lasts 5 s at most. An ordinary hitch (under 5 s) changes
nothing: in-game behaviour is the same as before. The counter is read without a lock (sequence counter), because the
game reads it very often.

With the fix and the same 90 s stall: first frame at 94 s, 2,400 frames at 60 fps, no stop.

**Not to be done again**: I first declared these two functions in `runtime/cpu.h`. That header is part of the key of
every object of the recompiled game (`build.py`, `GEN_HEADERS`): changing one line in it recompiles the 902 batches on
every player's PC (21 to 66 minutes). Restored identical (compared byte for byte with the one of the published 1.0.2);
the declarations are at the top of `vk_render.cpp`. `cpu.h` and `simd.h` are only modified when there is no other way.

**What this does not solve.** The player still waits during the preparation; the game just no longer stops. In 1.0.3
the launcher precompiles before starting and the game no longer prepares everything at startup when the cache is
complete (`shaders_on_demand`): the wait only comes back if precompilation did not finish. Not tried on an RX 6800 XT.
A shader prepared at first use in the middle of a game is covered the same way.

## Stale textures: images without an object that are still drawn (evening of 2026-11-11, for 1.0.3)

**The defect.** Seen by the user: in the end cinematic of Corneria, drawings from the Arwing's hull (white stripes,
orange lines, yellow bar) on Slippy's forehead. Seen again on NVIDIA in a game played without a player; absent from
the opening cinematic.

**What is measured.** On the console, the GPU reads a texture's data from the game's memory. Here the data is copied
to video memory at first use, then the image is kept. The game destroys its texture objects and reuses their memory
for other textures, but keeps drawing with descriptors that lead to the image of the destroyed object (`refs` counter
at 0): that image was never compared with memory again. Diagnostic `RECOMP_TEX_AUDIT=n` (every n frames, the source
memory of each texture in use is compared with what was uploaded): all the stale textures found in three games are
images without an object, none has a live object; 34 at once when going from the menu to the departure cinematic
(masks of 1,696 × 1,696 and similar).

**The fix** (`vk_render.cpp`, `flush_recheck`, called when a texture is bound, once per displayed frame): an image
without a live object that is still drawn is compared with memory, and uploaded again if it changed. Source released
to Windows (`texture_release`): compared only if its pages were touched, which costs one lookup. Otherwise (small
texture, `memory_saver` off): hash redone every 30 frames, spread by address. Measured on three automatic games: 5 to 7
re-uploads per game (mostly 2,048 × 2,048 textures), 106 to 157 periodic checks, 60 fps median, no skipped draw.
`RECOMP_NO_FLUSH_CHECK=1`: old behaviour. `RECOMP_FLUSH_LOG=1`: each re-upload is logged.

Added at the same time: `nvnMemoryPoolFlushMappedRange` is no longer ignored (`pool_flushed`, registry of flushed
ranges); a texture whose source is touched by a flush is compared again. This game hardly uses it (one call per game):
no measured effect, kept because it is the signal NVN provides.

**What is NOT verified.** Slippy's shot was not seen again with this fix: the two automatic games made with it ended in
a game over in the city, before the cinematic (the automatic player takes a random path), and a third was stopped by
the PC memory guard. What I have: one game with the diagnostic in "forced re-upload" mode (`RECOMP_TEX_AUDIT_FIX=1`),
where the face is clean (capture at frame 27,120), and an older game with nothing, where the defect is there. The link
between the defect and the images without an object is therefore likely, not demonstrated: I do not know which of the
re-uploaded textures is the forehead's. The user chose to consider that it works for now. To be checked by eye in the
next game; if the defect comes back, run again with `RECOMP_TEX_AUDIT=30 RECOMP_FLUSH_LOG=1` and read the "STALE" lines
around the shot.

**Ruled out.** Data rewritten under a live texture object (detail levels loaded afterwards): the audit found none.

## Launcher: larger window, nothing opens during the build any more (evening of 2026-11-11, for 1.0.3)

Requests from the user: "the launcher's video is published on GitHub, I do not want the first launch to be used to
record the cutscene, it can be confusing for an ordinary user" and "make the launcher window a bit larger".

- **Background footage.** A build (the first one like the following ones) never starts the game to record it any more,
  Then, at 23:00, the user settled it: "there is no re-recording, the launcher uses the video from the repo, nothing
  more". The `extraits` step of `preparer.py`, the "RE-RECORD FOOTAGE" button of Settings and their texts are removed:
  nothing creates, replaces or deletes these files any more. `--etapes …,extraits` and `--sans-extraits` (old
  launchers) are accepted and ignored. Without footage the launcher shows its background without video. The runtime's
  recorder (`RECOMP_RECORD_DIR`, `record.cpp`) stays, as a development tool.
- **Shader survey.** During the first build the game used to run for about fifteen seconds in a window to collect the
  shaders it creates at startup: that is what a player saw opening by itself. It now runs with no visible window
  (`RECOMP_WINDOW_HIDDEN=1`, `present.cpp`: the window exists for Vulkan but is never shown, not even in the taskbar).
  Test: 1,200 frames at 60 fps with no window; real `pipelines` step on the test install, survey done in 14 s.
  Launcher and README texts updated to match.
- **Window.** 1,200 × 720 at 100 % instead of 1,000 × 600 (`ECHELLE = 1.2` in `lanceur.h`). Drawing and clicks stay in
  the logical 1,000 × 600 frame: it is the display scale `g.dpi` that is multiplied (`dpi_fenetre`), so nothing has to
  be laid out again and text stays sharp. On a screen that is too small the scale is reduced so the window fits (down
  to 0.75). Captures of the home screen and of Settings checked by eye.
- Under "Animated background", "taken from your copy" becomes "provided with the launcher".

- **Text.** All font sizes go through `format()` in `dessin.cpp`, multiplied by `TAILLE_TEXTE = 0.9` (request: "make
  the text a bit smaller"). The layout does not move.
- **Launcher icon.** The window took the game's icon once the game was built (`icone_jeu`): removed, the launcher keeps
  its own everywhere (request: "it shows the game's icon instead of the launcher's").
- **Game name for Windows.** `link.py` adds version information to `recomp_main.exe`: description "StarFox Remake",
  product "StarFox Remake [recompiled]", version of the sources. Task Manager and the volume mixer show that name
  instead of "recomp_main"; the file keeps its name. Checked: description read by Windows on the file and on the
  running process.

**Incident of the same evening.** The old "RE-RECORD FOOTAGE" button deleted the footage before recording: game window
closed at 21:26, no footage left, `paquet.py` failing ("aucun extrait"). The six published files were put back,
identical (SHA-256). The button no longer exists.

Note: the `launcher` check failed once on a loaded PC (one update question did not appear in time, 19 checks out of
24), then passed 24 out of 24 on its own. Sensitive to load, not a launcher defect.

## Keyboard keys editable from the launcher (evening of 2026-11-11, for 1.0.3)

Request from the user: "make it possible to change the controls from the launcher, with 2 default mappings (one in
WASD (QWERTY) and one in ZQSD (AZERTY))".

**The game** (`runtime/os/settings.h`, `settings.cpp`, `input.cpp`). One key per controller action: 12 buttons, 4 D-pad
directions, 4 directions and the click of each stick, so 24 keys (`Settings::keys`). They are read from `recomp.ini`,
keys `key_a`, `key_b`… `key_rs_right`, section `[keyboard]`, as scancodes: the physical position of the key, `0xE0xx`
for an extended key (arrows, right Ctrl…), 0 for no key. Without these keys, the usual positions (same as 1.0.2).
`MapVirtualKeyW(…, MAPVK_VSC_TO_VK_EX)` then `GetAsyncKeyState`; the numeric keypad answers as digits and as
navigation keys. Enter, Backspace, Esc and Tab remain menu shortcuts (A, B, +, -) as long as the player does not give
them to an action. The game's log says how many keys differ from the default positions ("keyboard: N key(s) changed").

**The launcher** (`lanceur.cpp`, `dessin.cpp`, `textes.cpp`). The Controls page shows one box per key: a click, then
the wanted key (Esc or a click: cancel). A key already used by another action is swapped. At the top, a "Keyboard keys"
selector: two presets, "WASD (QWERTY)" and "ZQSD (AZERTY)", and "Custom" as soon as a key has been changed. The presets
are defined by the letter printed on the key and resolved on the keyboard layout set in Windows
(`MapVirtualKeyW(letter, MAPVK_VK_TO_VSC)`):
- WASD: left stick W A S D, Y on Z, L on Q, + on M;
- ZQSD: left stick Z Q S D, Y on W, L on A, + on the comma;
- the rest is shared (A: C, B: X, X: V, R: E, ZL: R, ZR: T, -: N, clicks F and H, right stick I J K L, D-pad: arrows).
On a QWERTY keyboard the first one, on an AZERTY keyboard the second one, give exactly the game's default positions:
that is the one the selector shows as long as the player has changed nothing. The 24 keys are only written to
`recomp.ini` at the first change. Changes apply the next time the game starts (settings are read at startup).

**Tests.** `essai_touches_launcher.py` (session work folder, not in the repository): test launcher on the test install,
clicks and keys sent to its window, `recomp.ini` read after each step: 16 checks out of 16 (change, swap, cancel with
Esc, extended key, both presets on this AZERTY PC). Game linked and started with 5 keys changed: "keyboard: 5 key(s)
changed", no "invalid" line. Captures of the page checked by eye (ZQSD preset shown by default on this PC). **Not
tried**: keys pressed during a game (the game window must be in the foreground); for the user to do.

Controllers cannot be remapped: buttons by position, as before.

## Game memory: what could be given back to Windows (census, 2026-11-12)

The user's question: the game takes too much memory; could we not have a "dynamic reservation", taking memory as it
is needed and giving it back when the game no longer needs it? The first half exists since 1.0.3 (on-demand commit, by
2 MB blocks). The second half only works when the game itself gives back a whole reservation (UnmapPhysicalMemory, at
area changes): inside its reservations the game manages its memory alone and tells nobody when it frees an object.

**Diagnostic added** (`memory.cpp`, `RECOMP_MEM_CENSUS=s`, inactive without the variable): every s seconds, one page
in 16 of the committed on-demand ranges is examined. Empty: it contains only zeros; given back to Windows, it would read
back as zero, nothing would change for the game. Touched: the game read or wrote it since the previous census (method:
the page is removed from the process working set with `VirtualUnlock` on a page that is not locked, its content stays
in RAM; it comes back on the first access; `QueryWorkingSetEx` tells). Reads go through `ReadProcessMemory`, which does
not trigger the on-demand commit. Estimates: sample fraction × exact committed memory, in total and per range. Cost:
0.14 to 0.55 s per census on a separate thread.

**Measurement** (Corneria mission played without a player, 1440p, 10 minutes, census every 45 s, Zen closed):

| | Value |
|---|---|
| Committed memory of the process | 7.7 to 9.7 GB (peak 9.69) |
| Game memory in the on-demand ranges | 2.9 to 3.9 GB (texture data, 1.3 to 2.9 GB, is already in the temporary file) |
| of which empty pages (only zeros) | **1.30 to 1.35 GB, stable from start to end** |
| touched by the game in 45 s | 0.14 to 0.74 GB |
| untouched for 5+ censuses (≈ 4 min) | 1.6 GB, of which 1.24 GB of empty pages |
| untouched for 10+ censuses (≈ 7.5 min) | 1.56 to 1.59 GB |

The empty pages are mostly in reservations of 80 to 112 MB committed whole and 62-99 % empty (0x79d8c00000,
0x79de000000, 0x7946a00000, 0x7854c00000, 0x7867200000…): reservations cleared by the game or committed up front for
the kernel or the driver (`mem_ensure`), never filled. The big 3 GB reservation (textures) has almost none (1 to 3 %).
The dip to 20.9 fps at 430 s is an area change (1.3 GB of textures uploaded in 10 s), not a census.

**What could be given back without understanding the game**:
- empty pages: ≈ 1.3 GB, with no difference for the game (it would read zeros). To do: a periodic sweep which, under
  the `mem_fault` lock, protects the page read-only, checks it again, then decommits it; to exclude: windows imported
  into Vulkan (the GPU reads and writes there) and pages being released as texture data; on a later access, commit only
  the touched piece (otherwise the 2 MB block would commit the given-back pages again);
- full pages untouched for several minutes: ≈ 0.4 GB more, to be put in the temporary file like texture data; an access
  by the game would bring them back (short wait). Riskier, smaller gain.
That is ≈ 1.3 to 1.7 GB out of a 9.7 GB peak. The other levers remain those of the "In-game memory spikes" section:
cache of images without an object (up to 1 GB), spikes of the driver's compiler (2 GB, unresolved).

**Caveat on the measurement**: a page read only by the GPU (imported window) is not seen as "touched"; it must never be
given back. A single game measured; the automatic player's path changes from one game to the next.

## Game memory: empty pages given back to Windows (2026-11-12, for 1.0.3)

Follow-up of the previous section, at the user's request: the pages of game memory that contain only zeros are given
back to Windows during the game. The game sees no difference: if it comes back to them, it finds them as zeros, the
content they had.

**How** (`memory.cpp`, `vides_balayer`, a low-priority thread): at 10 s, 25 s, then every 30 s, the committed 64 KB
pieces of the on-demand ranges are examined.
- Candidates: read-write, in a 2 MB block committed for more than one sweep (`g_age`: a block that was just committed
  is often being filled), outside the windows imported into Vulkan (`mem_epingler` at import, `mem_desepingler` when
  the pool is freed: the GPU reads and writes there without going through a fault).
- Read with `ReadProcessMemory`, which does not trigger the on-demand commit. A piece already found full is read again
  only one sweep in four, and only if it is in RAM (`QueryWorkingSetEx`: nothing is brought back from the page file).
- Given back in runs of at most 2 MB, under the `mem_fault` lock (`g_rel_lock`) and the kernel guard taken exclusively
  (otherwise the run waits for the next sweep): read-only protection, second check, then `VirtualFree(MEM_DECOMMIT)` of
  the pieces still empty; the others go back to read-write. A write by the game in the meantime faults and waits for
  the lock, then finds the page decommitted: `mem_fault` commits its piece, and the write resumes on zeros.
- When the game comes back, `mem_fault` commits only the 64 KB piece that was touched (`g_vides`): the 2 MB block would
  commit again all the given-back pages around it.
- Kernel guard (`MemNoyau` in `hos.h`): held shared from the commit of a range to the end of the call that writes there
  without going through the game's processor, hence without a fault: romfs reads (`ReadFile`, `svc_fs.cpp`) and import
  of a window into Vulkan (`vk_render.cpp`).

**Setting**: `zero_page_release = true` in `recomp.ini` (appended at the end of old files); `false` turns it off; no
effect if `memory_saver = false`. Variables: `RECOMP_ZERO_PAGE_RELEASE=0/1`, `RECOMP_ZERO_SWEEP_S=s` (another period,
tests). Log: `empty game pages given back to Windows: on (sweeps at 10 s and 25 s, then every 30 s; pieces of 64 KB)` at
startup, then one
`[mem]` line per sweep that gives something back (one in ten otherwise): given back now, by this sweep, total, committed
again when the game came back, pieces eligible and read, runs postponed, duration.

**Measurement** (Corneria mission without a player, 1440p, Zen closed, same settings as the census, sweeps every 30 s
from the start; the game was closed at 443 s through its window, exit code 0, not a crash):

| | Without (census) | With |
|---|---|---|
| Empty pages given back | — | 1,050 MB at the first useful sweep (90 s), then 994 to 1,029 MB |
| Committed again when the game came back | — | 117 MB in 7 minutes |
| Committed memory of the process, every 30 s (GB) | 7.8 7.5 8.4 8.9 9.0 8.6 8.0 8.2 8.7 8.9 9.0 9.1 9.0 9.5 | 7.2 7.5 6.5 6.6 7.6 7.9 7.4 7.1 8.2 7.5 7.7 6.5 6.0 7.4 |
| Average and peak over these 7 minutes | 8.6 and 9.5 GB (9.69 GB in 10 minutes) | 7.2 and 8.3 GB |
| Empty pages left (census) | 1.30 to 1.35 GB | 0.31 to 0.34 GB |
| Duration of a sweep | — | 15 to 281 ms, on its own thread |
| Runs postponed, refusals from Windows, skipped draws | — | 0, 0, 0 |

The safe gain is the one the sweep measures itself: a bit more than 1 GB given back permanently. The gap between the
readings (1.4 GB on average) includes some chance: the automatic player does not follow the same path from one game to
the next. Frames per second: median 60 in both games.

Second game, with the amiibo service of the next section (3 minutes, new game: title screen, prologue, tutorial):
1,038 MB given back at 60 s, then 1,054 to 1,062 MB; 19 MB committed again; sweeps of 16 to 421 ms; no run postponed,
no refusal from Windows, no skipped draw; 60 fps from start to end. The peak of the process (9.0 GB) came before the
first useful sweep: a block is examined only after a whole sweep, hence from 60 s on.

Hence the first sweeps moved to 10 s and 25 s. Same start of a new game, 3 minutes: 733 MB given back at 25 s already
(304 runs postponed: the tutorial was loading, romfs reads and Vulkan imports held the kernel guard), 1,021 MB at 55 s,
then
1,017 to 1,041 MB; peak of the process 8.6 GB instead of 9.0; reading at 45 s: 7.9 GB instead of 8.6. Sweeps of 78 to
281 ms; 78 MB committed again in 3 minutes; no refusal from Windows, no skipped draw. This game went further into the
tutorial (cinematic): dips to 37.7-50 fps with many textures uploaded and the image cache capped (4.4 to 5 GB of
available commit on the PC); they do not follow the sweeps, which are too short to weigh on a 10 s average.

**Not done**: full pages untouched for several minutes (≈ 0.4 GB more, to be put in the temporary file like textures),
the cap of the cache of images without an object, the spikes of the driver's compiler (section "In-game memory
spikes").

## Amiibo (nfp:user): an NFC reader without a figure (issue #9, 2026-11-12, for 1.0.3)

Issue #9 (three players): after the tutorial, on the first visit to the campaign menu, "Single Player" no longer
responds. At that moment the game opens the amiibo service `nfp:user` (Initialize, AttachAvailabilityChangeEvent,
ListDevices, then Finalize three seconds later). This service was the generic stub: command 0 of the root returned a
stub object, AttachAvailabilityChangeEvent no event handle although the game expects one, ListDevices no device,
GetState "not initialized".

**Now** (`svc_misc.cpp`, `make_nfp_user`): the service imitates a console with an NFC reader (player 1's controller)
and no figure on it, like Ryujinx; this is the path the game knew on the console.
- `CreateUserInterface` (0) returns an `IUser` object; Initialize (0) and Finalize (1); GetState (19): initialized or not.
- ListDevices (2): one device (handle 0, player 1's controller); before Initialize: WrongDeviceState.
- StartDetection (3) and StopDetection (4): the device searches for a figure (GetDeviceState, 20), which never comes.
- AttachActivateEvent (17), AttachDeactivateEvent (18), AttachAvailabilityChangeEvent (23): a real event handle, never
  signaled.
- Mount, application data, figure information (5, 7 to 16, 24): WrongDeviceState failure (module 115, code 73), as
  without a figure. GetNpadId (21): player 1. GetApplicationAreaSize (22): 0xD8.
- Any other command: generic stub, written to the log.

**Not verified**: our test games start from saves of a finished campaign, or from a new game that stays in the
tutorial (the automatic A press cannot bank the ship); none goes through this menu, and the game never opened
`nfp:user` in them. The link between this service and the stuck button is not proven. To be confirmed by an affected player (new game, tutorial,
then the campaign menu), or with a save taken just after the tutorial.

## Game memory: forgotten pages put in the temporary file (2026-11-12, for 1.0.3)

Follow-up of the empty pages, at the user's request: the full pages of game memory that the game has not touched for
4 minutes are put in the temporary file of the textures, and read back if it comes back to them. The census estimated
them at 0.3-0.4 GB.

**How** (`memory.cpp`, `vides_balayer`, same thread and same sweeps as the empty pages):
- Knowing that a 64 KB piece is no longer touched: the sweep takes it out of the process working set (`VirtualUnlock`
  on pages that are not locked; their content stays in RAM, on the Windows modified page list). On the first access by
  the game, the runtime or the kernel, the page comes back (soft fault, about a microsecond); `QueryWorkingSetEx` tells
  the next sweeps. The check is done at the start of the sweep, before its reads, which would bring pages back.
- Only the pieces found full by the empty-page sweep are watched, outside the windows imported into Vulkan. Pieces are
  taken out from the 4th sweep on, at most 128 MB per sweep, rotating over all the full pieces; a single `VirtualUnlock`
  per 2 MB block (64 at most, a 2 ms pause every 8). A piece found touched waits 4, 8 then 16 sweeps before being taken
  out again; a piece read back from the file, 16.
- A piece that did not come back for 8 sweeps (4 minutes) is put away: under the `mem_fault` lock and the kernel guard
  taken exclusively, read-only protection, write to the file, decommit; it enters `g_rel` like released texture data,
  marked `Rendu::froid` (counted apart from the textures). Runs of at most 2 MB, a 1 ms pause before each; same for the
  empty pages, a pause every 8 runs: a game thread waiting for the lock gets through (an SRW lock released then taken
  again at once by the same thread does not always let the waiters through).
- When the game comes back: `mem_fault` reads the 64 KB piece back from the file, as for a texture; `mem_ensure` and
  `mem_restore` do the same for a whole range.
- Locks are held at normal priority (the sweep thread is below normal): no priority inversion. The empty pages also
  check, under the lock, that the run is still committed read-write from end to end.
- Known limit, the same as for textures: while a page is being restored (less than a microsecond between its commit and
  its copy), another thread that accesses it without faulting reads zeros or sees its write overwritten; two threads
  would have to start touching the same page, forgotten for minutes, within the same microsecond.

**Setting**: `cold_page_release = true` in `recomp.ini` (appended at the end of old files); no effect if
`memory_saver`, `texture_release` or `zero_page_release` is `false`. Variables: `RECOMP_COLD_PAGE_RELEASE=0/1`,
`RECOMP_COLD_SWEEPS=n` (sweeps without access before a piece is put away, tests). Log:
`forgotten game pages put in the temporary file: on (...)` at startup, then one `[mem]` line per sweep that puts
something away (one in ten otherwise): put away now, by this sweep, in total, read back when the game came back, pieces
watched, taken out of the working set, runs postponed, duration. The file size in the textures line (`file … MB`)
counts them too.

**Measurements** (Corneria mission without a player, 1440p, same save copy as the previous games):
- Accelerated test (sweeps every 10 s, put away after 3 sweeps without access; first version): up to 931 MB put away;
  830 MB read back while Corneria loads, as it reuses the memory of the menu (read back from the file before being
  rewritten); no error, normal images.
- 10-minute game with the real settings (first version): first pieces put away at 5 min 28, 465 MB at 9 min 31 and
  still rising, 4 MB read back, no error. But frame-rate dips: the 10 s windows that contain a sweep fell to 56.7 fps on
  average (7 of 25 under 55) against 58.6 for the others. Cause: one `VirtualUnlock` per 64 KB piece (thousands per
  sweep) and runs of 256 KB put away (hundreds of protection changes and decommits); each of these calls interrupts
  every processor running the game to flush its TLB.
- Final version (one `VirtualUnlock` per 2 MB block, runs of 2 MB): 235 MB put away at 7 minutes, nothing read back, no
  error; windows with a sweep 57.9 fps (3 of 18 under 55), without 58.4 (3 of 24). Reference with the empty pages only:
  58.4 and 58.4; without any sweep (census): 58.0 and 58.8. This game was stopped at 7 min 09 by the test's guard:
  another program had taken memory, only 2.4 GB of available commit was left on the PC.
- Committed memory cannot be compared from one game to the next (the automatic player's path changes it by ±1 GB): the
  safe measure is the sweep's counter, each byte put away being decommitted.

Gain: 0.2 to 0.5 GB after 5 to 10 minutes of play, growing with the length of the game. Price: a few tens of
microseconds reading the file when the game comes back to a forgotten page.

## Launcher memory alert: 10 GB instead of 13 (2026-11-12, for 1.0.3)

The launcher refused the first click on JOUER (PLAY) below 13 GB of available commit (section "Game memory: textures
removed from RAM…"), a threshold computed when the game committed ≈ 9.7 GB. Since the empty pages and the forgotten
pages, the user's 19-minute game committed 6.4 GB on average and 7.4 GB at most; it was started with 9.6 GB free,
without any problem. At the user's request, the alert now only comes below 10 GB: `jouer()` in `lanceur.cpp`. The game
log (`host_main.cpp`, "available commit … TOO LOW") follows the same threshold. Thinner margin than before for the
spikes of the driver's compiler (up to 2 GB, section "In-game memory spikes"): if the game stops for lack of memory,
the launcher says so (code 4) as before.

## DLSS, 3D render scale and speed measurements (night of 2026-11-12)

### What the game does with the console's DLSS

The game calls NVN's DLSS API (traced with `RECOMP_DLSS_TRACE=1`): `nvnDlssNetworkBuilder*` (method 0, preset 5,
flags 0x4a, at most 3 evaluations), `nvnDlssNetworkInitialize`, then every frame `nvnDlssParameters*` (color, depth,
motion vectors, output, mask, subrectangles, jitter, motion-vector scale: (−480, 270) at 960×540, i.e.
(−0.5 × width, +0.5 × height)) and `nvnCommandBufferEvaluateDlss`. The engine only uses it at its console scale (0.5),
as anti-aliasing at the internal resolution (the output has the input's size).

At 0.5 the engine also runs a compute shader (059b307b6448e8a1, 128 threads) made of the console's tensor-core matrix
instructions, with no Vulkan equivalent: this is why "Like the console" gave a black 3D scene since 1.0.0.
`nvnCommandBufferEvaluateDlss` now copies the input into the output (enlarged if needed), which is not enough without
that shader.

### 3D render scale (render_scale) instead of "Like the console"

From 0.67 to 1.0 the engine renders smaller then enlarges with its temporal anti-aliasing (`taa_resolve`, fragment
7d70390948abb483): the picture is correct. (Corrected in the afternoon: `taa_resolve` runs at the render size and
`upsample.frag` enlarges bilinearly; 0.67 is just above the scale where the console's DLSS takes over. See "DLSS super
resolution, the engine's upscale paths, camera cuts" below.) Hence `render_scale` (100, 85, 75 or 67 %) in recomp.ini
and in the launcher ("100% (native)", 85%, 75%, 67%), injected into `render.resolution_scale(_console)` with
`render.dynres_enabled = false`. `native_resolution = false` (the old "Like the console") means 67 % when
`render_scale` is missing. Test variable: `RECOMP_RENDER_SCALE`.
Measured at 75 % (1440p, 120 Hz, same run): GPU-bound scenes go from 80-88 to 99-105 fps (+17 to 30 %);
CPU-bound sequences do not move.

The engine's dynamic resolution (`render.dynres_*`, bounded to 67-100 %): tried, it does not kick in here (internal
size and UV bounds of `taa_resolve` always full, `RECOMP_DLSS_PROBE` probe). It probably depends on the game's GPU
time measurements, which the recomp does not provide: a lead for later. Along the way, a `RECOMP_CVARS` entry now
replaces the recomp's entry of the same name (`svc_fs.cpp`) instead of making a duplicated key, of which we do not
know which one the engine keeps.

### Where to plug a real DLSS (NVIDIA SDK not downloaded)

The `taa_resolve` pass (fragment 7d70390948abb483) has exactly DLSS's inputs:

| Input | Where in the pass |
|---|---|
| depth | texture whose handle is at +0x70 of bank 2 (R channel, nearest of 5 taps) |
| current color (jittered) | handle at +0x78 (RGB) |
| history | handle at +0x80 |
| motion vectors | handle at +0x88 (RG, NDC units: UV = (0.5·x, −0.5·y)) |
| jitter | bank 6, words 10 and 11 (UV units; y with the opposite sign) |
| input pixel size, UV bounds | bank 6, words 2-3 and 4-5 |
| outputs | target 0 (resolved color), target 1 (next history) |

Probe `RECOMP_DLSS_PROBE=1` (`dlss_sonde`, one "dlss" line every 60 frames, rendering unchanged); reading of
2026-11-12 at native 1440p: depth 2560×1440 R32F, color and history RGBA16 UNORM (VkFormat 91; first written down
here as RGBA16F, wrongly), motion vectors RG16 SNORM, target 0 in NVN format 56 (RGBA8 sRGB), target 1 (next
history) RGBA16 UNORM; pixel size 1/2560 and 1/1440, jitter 7·10⁻⁵ to 1.8·10⁻⁴ in UV, i.e. 0.2 to 0.5 pixel. For
DLSS, the console's motion-vector scale is authoritative: (−0.5 × width, +0.5 × height).

The real DLSS was then plugged there (next section). Two corrections to the table above came out of reading the
translated shader: the color and the history are YCoCg, and the "depth" is not the hardware depth.

### Real DLSS through NVIDIA NGX (2026-11-12, morning; not published)

With the user's approval, the official DLSS SDK 310.9.16 was downloaded from github.com/NVIDIA/DLSS (each file checked
against the git hashes of the tag) into `sdk/DLSS-310.9.16/`, outside `recomp/`: none of its files enters the
repository or the package. `nvngx_dlss.dll` (signed by NVIDIA) is not provided with the recomp either.

**Calling NGX.** The SDK reaches NGX through a static library built for MSVC (`nvsdk_ngx_s.lib`), which our
MinGW / Clang build cannot link. The NGX core belongs to the NVIDIA driver (`_nvngx.dll` in the driver store, folder
in the registry, `HKLM\SYSTEM\CurrentControlSet\Services\nvlddmkm\NGXCore`, value `NGXPath`) and exports the Vulkan
entry points (`NVSDK_NGX_VULKAN_*`): `dlss.cpp` loads it and calls them directly; the parameter table is a C++ object
of the driver, called through its virtual table (MSVC layout). The NGX structures are declared again in `dlss.cpp`
(no SDK header in the recomp). ⚠ The argument order of the core's `Init_ProjectID_Ext` and the virtual table slots
were found by disassembling the SDK's static library, which the SDK license forbids (section 4.a): see "License"
below.

Standalone test first (`essai_ngx.cpp`, scratchpad, not in the repository; RTX 5070 Ti): NGX initialization and DLSS
availability fine; device extensions asked by NGX: `VK_NVX_binary_import`, `VK_NVX_image_view_handle`,
`VK_KHR_buffer_device_address`, `VK_KHR_push_descriptor` (no instance extension). GPU time of one evaluation, DLAA
2560×1440: model K 0.83 ms, M 2.44 ms, L 3.18 ms; K in Quality mode 1707×960 → 2560×1440: 0.75 ms. A uniform input
comes out unchanged. A few early runs crashed after `ReleaseFeature`, while destroying the parameter tables or
shutting NGX down (not reproduced later): the game never does either (the process exit cleans up).

**What taa_resolve really reads and writes** (translated shader, `shader_cache/7d70390948abb483.frag.glsl`):
- color (+0x78) and history (+0x80): (Co + 0.5, Y, Cg + 0.5) in YCoCg, on an RGB already compressed: x / (1 + x)
  when bit 0 of bank 6 word 14 is set, otherwise square root. Target 1 receives the new history in the same layout;
  target 0 (RGBA8 sRGB) receives the decoded linear color: x / (1 − x), or x²;
- "depth" (+0x70, R32F) is the linear depth of the ambient occlusion pass (`ssao_sao_z_input`; taa_resolve keeps the
  nearest of 5 taps above word 19, 1.0001), useless for DLSS. The hardware depth is the D32F_S8 attachment of the
  prepass (`shader_graph_default.prepass`), which also writes the motion vectors (RG16 SNORM, its target 1);
- jitter: the current color is read at uv + (w10, −w11), in UV of the input textures; motion vectors are not
  jittered (the history is read at uv − (0.5 x, −0.5 y)).

**Integration** (`vk_render.cpp`, `dlss_taa`, called by `draw` at the taa_resolve draw):
1. pre-pass (`dlss_avant.comp`): YCoCg → RGB (still compressed), motion vectors × (−0.5 × width, +0.5 × height),
   in pixels (RG16F);
2. DLSS: that color, the hardware depth (depth attachment of the draw that wrote the motion vectors, else the last
   D32F depth of the same size; inverted, near = 1), the motion vectors (render resolution), jitter in pixels
   (w10 × width, −w11 × height of the input textures), reset after a pause of more than 4 frames; output RGBA16F at
   the targets' size. DLAA when the render size equals the output size, otherwise Quality, Balanced, Performance or
   Ultra Performance by the size ratio (`render_scale`);
3. post-pass (`dlss_apres.comp`): target 1 = history in the engine's YCoCg layout, and the linear color, blitted
   into target 0 (sRGB format: no storage writes).
The SPIR-V of the passes is in `dlss_spirv.h` (`runtime/os/dlss_spirv.py`, glslang). Formats, sizes or depth not as
expected, or NGX refusal: the original draw runs, logged once per reason ("dlss"); three failed evaluations in a row
switch DLSS off for the session. The creation of the DLSS feature (a few hundred ms) is out of the game's clock
(`rt_stall_begin`).

Settings (recomp.ini, appended to existing files): `dlss = off | dlaa | quality | balanced | performance |
ultra_performance` and `dlss_model = dlss4 | dlss45` (models K and M). In the four super resolution modes the 3D
render scale follows the mode (66.67, 58, 50, 33.33 %) instead of `render_scale`, as long as the NGX core and
`nvngx_dlss.dll` are there (`dlss::echelle_dlss`, read by `recomp_cvars` before Vulkan exists). Below 67 % the engine
used to switch to the console's DLSS network (black 3D): the engine has a `render.dlss_allowed` variable (found in
the strings of main, with `render.taa_allowed`, `render.dlss_preset`, `render.upscale_mip_bias_override_scale`),
injected as `false` below 66.5 % so that it keeps its TAA path, which our DLSS replaces — to be checked in game.
(Checked in the afternoon: not enough, 50 % has a second console path; see the next section.)
Launcher: new "GRAPHICS" page (resolution, frame rate, display mode, DLSS mode, DLSS model, 3D rendering; the
latter greyed out with the mode's scale when a DLSS mode sets it), first entry of the left menu; the full screen /
windowed toggle of the home screen moved there; the DLSS help line says when `nvngx_dlss.dll` is missing next to the
game.
`nvngx_dlss.dll` is looked for in `RECOMP_DLSS_DIR`, next to recomp_main.exe, then in its `dlss` folder; NGX's own
files go to the `ngx` folder next to the executable. Test variables: `RECOMP_DLSS`, `RECOMP_DLSS_MODEL`, `RECOMP_DLSS_DIR`,
`RECOMP_DLSS_PRESET=<letter>`, `RECOMP_DLSS_LOG=1` (NGX log in the recomp log), `RECOMP_DLSS_JITTER_FLIP` and
`RECOMP_DLSS_MV_FLIP` (1 flips x, 2 flips y).

**License (decision left to the user).** NVIDIA RTX SDKs license of the SDK: 4.a forbids reverse engineering,
decompiling or disassembling any part of the SDK (done here on the static library, see above); 4.e forbids using the
SDK in a way that makes it subject to an open source license; 1.c and 2 allow distributing its files inside an
application, under conditions. Ways out: an MSVC-built bridge linking the official static library as intended (needs
Visual Studio Build Tools), and `nvngx_dlss.dll` fetched by the player from NVIDIA rather than shipped with a GPL-3.0
package.

### DLSS super resolution, the engine's upscale paths, camera cuts (2026-11-12, afternoon; not published)

The user watched the morning's test windows and saw three defects: black 3D, blurry areas and ghost frames. Causes
and fixes:

**Passes of a frame** (`RECOMP_VK_DEBUG=3600`, opening cinematic, summarized by a scratchpad script):
- native: scene, bloom, `fxaa_luma.frag` (tone mapping, YCoCg output in RGBA16), `taa_resolve`, the interface
  (`vui*`), `backbuffer.frag`;
- below 100 %: the same passes at the render size, then `upsample.frag` (fragment 45f8409ea692850d: one bilinear tap
  of the TAA output, UV × bank 6 words 8-9; bit 0x80 of word 10: the shader encodes sRGB itself) into the screen-size
  target, then the interface. This bilinear enlargement is what made the morning's Balanced test blurry: our DLSS
  only anti-aliased at 58 % and the engine enlarged afterwards;
- `render.dlss_allowed` (true by default; "Allows use of DLSS (Currently Nintendo only)") from a ratio of 1.5 (scale
  ≤ 0.6667): no `fxaa_luma` nor `taa_resolve` but `present.frag`, `dlss_velocity.frag` (RG16F + R8 bias mask),
  `nvnCommandBufferEvaluateDlss` (our stub copies), `upsample.frag` into a render-size target, then a compute shader
  (48e14554faa3dae5) missing from the cache: black 3D. 0.67 (the night's lowest `render_scale`) is just above the
  threshold, 0.6667 (DLSS Quality) just below;
- `render.ndsr_allowed` (true by default; "Allows use of NDSR (Nintendo only)") at 0.5: `upsample.frag` writes a
  render-size RGBA8 image and the NDSR compute shader (059b307b6448e8a1, tensor-core instructions) enlarges it:
  black 3D (the "Like the console" setting of 1.0.x, and the morning's Performance test).

Both variables are now always `false` (`recomp_cvars`, `svc_fs.cpp`): at any scale the engine runs `taa_resolve`
then `upsample.frag`. Checked: at 50 % without DLSS the 3D scene now shows (enlarged bilinearly), where it was black.

**Super resolution** (`vk_render.cpp`): `dlss_agrandir`, called at each `upsample.frag` draw, writes down the size of
its target and of its source. When `taa_resolve`'s targets have the size of that source, `dlss_taa` asks DLSS for an
output of the upsample target's size (Quality, Balanced, Performance or Ultra Performance by the ratio), keeps the
history in a separate image, blits the DLSS output down (linear filter) into `taa_resolve`'s target 0 for whoever
reads it, and `dlss_agrandir` replaces the `upsample.frag` draw by a copy of the full-size output (refused, and logged
once, if the target is not RGBA8 sRGB or the shader encodes sRGB itself). The first 3D frame still goes through DLAA
at the render size (the upsample target is not known yet), hence two creations in the log. Checked at 1440p (RTX 5070
Ti, model K), sharpness of the opening cinematic's frame 3601 (variance of the Laplacian of the luminance, 80 %
centre; same frame in every run): native TAA 19.1; Quality 1707×960 → 2560×1440 20.2; Performance 1280×720 → 2560×1440
20.5; Ultra Performance 853×480 → 2560×1440 16.9; the morning's Balanced (DLAA at 58 % then bilinear) 11.4; 50 %
without DLSS (bilinear) 10.0. Every mode holds 60 fps (average interval 16.8 ms over the run, like native TAA).

**Camera cuts.** The game's TAA needs no reset at a cut: it clamps its history to the neighbourhood of the current
frame. DLSS does need one, and the morning's code only reset after a pause of the 3D rendering. Bank 6 word 13 of
`taa_resolve` is the weight of the current frame in its blend (constant 0.0625): not a cut signal. The camera is:
`dlss_camera` reads bank 7 of the prepass fragment (f14dbbfacf9715f3), at the first draw of the motion-vector pass of
the frame: the view-projection matrix (words 32-47, column-major; the vertex shader reads the same), the one the game
gives for the previous frame (words 96-111), and word 434, by which the prepass multiplies its motion vectors. Over
7,048 frames of the opening cinematic (`RECOMP_DLSS_PROBE=2`, scratchpad script `cam_coupes.py`), word 434 is 0
exactly at the 13 cuts and 1 everywhere else, and at those frames only the game's "previous" matrix stops being the
previous frame's (bit-identical otherwise). So at a cut the motion vectors are zero, DLSS took the new shot for a
still one and kept the previous shot in its history: the ghost frames. `dlss_coupe_camera` now resets DLSS when word
434 is 0 or the game's previous matrix differs from ours (12 cuts detected in each later run). Checked in split screen
at the cuts, without (`RECOMP_DLSS_NO_CUT_RESET=1`) and with the reset: without it, the first frame of the cut to
General Pepper's hologram still shows red and green patches of the previous shot (Fox, the hologram table) on the DLSS
half; with it, the DLSS half is as clean as the TAA half. Rotation and jump of the camera centre are logged too, but
neither would do as a criterion: at the 13 cuts the rotation goes from 0 to 173° and the jump from 0 to 56,600 units
(one cut keeps the camera where it was), while the first frame after a gap in the 3D rendering jumps by 14 units
without being a cut.

**Area 6: frozen picture, then the missing crosshair** (user's report of 14:20, DLSS 4.5 Quality at 120 Hz; reproduced
from a copy of their save, right after Macbeth). At the start of the Area 6 mission the game renders a second, small
3D view (306×265: the portrait of the dialogue box, with its own prepass, depth pyramid and `taa_resolve`) besides the
scene. With a single DLSS feature, `dlss_taa` recreated it at each change of view, twice per frame, and released the
old feature and the resized intermediate images after a `vkDeviceWaitIdle`, while the command buffer being recorded
still held the other view's evaluation: 17 ms later, `VK_ERROR_DEVICE_LOST`; the game went on (sound, rumble) but
nothing more was drawn. Fixes: (1) DLSS takes only the main view, the largest `taa_resolve` target of the last 300
frames; a view under half its area keeps the game's anti-aliasing (logged once, "smaller secondary view"); in super
resolution DLSS waits for the scene's first `upsample.frag` instead of creating a DLAA feature replaced at once (one
creation per run instead of two), and a small view's own upscale cannot overwrite the scene's; (2) nothing is released
while recorded commands may still use it: replaced NGX features (`dlss::menage`) and images (`g_dl.morts`) are
released at the start of a recording, once the GPU has finished the submission that could read them (the rule of
`drop_images`); (3) one camera per view (keyed by its motion-vector image), so that the portrait's cuts do not reset
the scene's DLSS. Checked on the same save, 150 s each, DLSS 4.5 Quality and DLAA at 120 Hz: one creation, no lost
device.

The user then saw in the test window that the Arwing's crosshair was gone in super resolution (it was there in DLAA):
the game draws it into `taa_resolve`'s target after it and before `upsample.frag`, and the DLSS output, computed at
`taa_resolve`, replaced that upscale. `dlss_taa` now copies target 0 as it leaves it (`g_dl.base`); at
`upsample.frag`, `dlss_composer.comp` compares the game's target with that copy (bilinear reads, sRGB decoded): where
they differ, the game's bilinear upscale is taken, as `upsample.frag` would; elsewhere the DLSS output stays untouched
(both reads are bit-identical there). Checked on the same save in Quality: crosshair and lock-on circle back, sharp
scene around them.

`dlss_spirv.py` moved from `recomp/shaders/` to `recomp/runtime/os/` (exported with the runtime, `.py` added for that
folder in `depot.py` and `paquet.py`): every change to a script of `recomp/shaders/` made the build redo its "shaders"
step (extraction and translation of the 2,388 game shaders) at each player's update; a `.py` of `runtime/os/` counts
in no step signature (`preparer.py`, `DEPENDANCES`).

**Test tools.** `RECOMP_DLSS_SPLIT=1`: split screen on the same frame, the game's TAA on the left (its original draw,
with its own history), DLSS on the right (the right half of its output copied over; in super resolution the split is
made at `upsample.frag`). `draw` was split into `draw` (timer, lock) and `draw_verrouille` (body) so that `dlss_taa`
and `dlss_agrandir` can replay the original draw. `RECOMP_DLSS_SNAP_CUTS=n`: snapshots 0, 1, 2 and 4 frames after each
of the first n detected camera cuts. `RECOMP_DLSS_NO_CUT_RESET=1`: no reset at the cuts (the morning's behaviour).
`RECOMP_DLSS_PROBE=2`: the camera of every frame in the log.

### Choice of the graphics card, DLSS only on NVIDIA RTX, experimental upscaling (2026-11-12, evening; not published)

The user's request: some players will launch with an AMD card; the launcher must let the player choose the GPU, DLSS
must not be selectable on a card that is not NVIDIA, and every upscaling option must be labelled experimental.

**Game.** New `recomp.ini` key `gpu` (`settings.cpp`, block `kCleGpu` appended to files from earlier versions;
`RECOMP_GPU` now goes through it): `auto`, or a text searched in the card names, case-insensitive (the launcher writes
the full name; by hand, part of it is enough: `AMD`). `vk_render.cpp`, `choisir_carte`: the first card whose name
contains that text; otherwise (`auto`, or no card with that name any more) the discrete card with the most video
memory (largest `DEVICE_LOCAL` heap), failing that the card with the most; on a tie, the first. Before: the last
discrete card in Vulkan's order, which the launcher could not predict (the order can differ between programs). Log:
`GPU available: <name> (discrete, 15.6 GB)` for each card, then `GPU: <name> (Vulkan x.y, automatic choice)` or
`(…, chosen in the settings)`, and `gpu = <text>: no graphics card with that name, automatic choice`.

DLSS only runs on an NVIDIA card (`vendorID` 0x10DE) whose name contains "RTX" (`dlss.cpp`, `carte_dlss`, same rule as
the launcher). The super resolution mode sets the render scale when the engine variables are read (`svc_fs.cpp`),
before Vulkan is initialized: `vkr::carte_prevue` therefore makes the same choice on a temporary Vulkan instance (local
function pointers, nothing shared with `init`), once, and only when a DLSS mode is requested. On another card the DLSS
mode in `recomp.ini` has no effect ("DLSS needs an NVIDIA RTX graphics card (the game will use …)") and 3D keeps
`render_scale`. Before, an NVIDIA GTX card in Quality was rendered at 67% with the game's anti-aliasing.

**Launcher.** `cartes_lister` (`lanceur.cpp`), in a thread at startup: the cards listed by Vulkan, as the game sees
them (`vulkan-1.dll` loaded at run time, headers from `runtime/third_party`: `-I` in `construire.py`); 190 ms here; one
line per name; `lanceur.log`: `graphics cards (Vulkan, 188 ms): NVIDIA GeForce RTX 5070 Ti (discrete, 15.6 GB); AMD
Radeon(TM) Graphics (integrated or other, 10.5 GB)`. `carte_du_jeu` repeats the game's choice. Graphics page, first
row "Graphics card": "Auto: GeForce RTX 5070 Ti" (the card the game will take), then each card (names without "(TM)"
or "(R)", "NVIDIA" dropped before "GeForce"); the full name goes into `recomp.ini`, with its explanation if the key
was missing (before the `[keyboard]` section if there is one). If the card that will be used is not an NVIDIA RTX:
DLSS "Unavailable" and greyed out (help "NVIDIA RTX cards only"), model greyed out, 3D rendering adjustable; the DLSS
mode stays in `recomp.ini`, found again when going back to the NVIDIA card.

**Experimental.** Every upscaling option is labelled experimental: amber help "experimental upscaling" on DLSS
Quality, Balanced, Performance and Ultra Perf.; on 3D rendering, "experimental: faster, less sharp" below 100%,
"experimental: enlarged by DLSS" when the DLSS mode sets it, and in grey "below 100%: experimental, faster" at 100%;
the note at the bottom rewritten; comments of `render_scale` and `dlss` in `recomp.ini`. DLAA (native rendering) is not
upscaling: no label.

Changing the card changes the `pipelines.ok` signature (vendor and model of the card): at the next PLAY the shader
preparation is redone for the new card (a single `pipelines.cache`).

**Tests.** `construire.py --classe <Name>`: a test build of the launcher with another window class (one instance per
class), which runs next to the player's launcher without touching it. `scratchpad/essai_gpu_launcher.py` (test
install, simulated clicks, `recomp.ini` read back after each click): 9 checks out of 9 (cycle Auto → RTX 5070 Ti →
Radeon → Auto, `gpu` key explained, DLSS and model clicks without effect on the AMD card, 3D rendering adjustable,
block before `[keyboard]`); captures in French and English; `essai_gpu_dll.py`: with `nvngx_dlss.dll` next to the game,
the DLSS help in Quality turns amber. Game (test install, `scratchpad/chaine_gpu.sh`): without a `gpu` key, the game
appends its block, takes the RTX 5070 Ti ("automatic choice") and creates DLSS Quality (1707×960 → 2560×1440);
`gpu = Matrox`: "no graphics card with that name, automatic choice", DLAA created; `gpu = AMD Radeon(TM) Graphics`
with DLSS Quality requested: "DLSS needs an NVIDIA RTX graphics card (the game will use AMD Radeon(TM) Graphics)",
`render.resolution_scale = 1.0000`, the game on the AMD card (2,388 shaders ready in 19.9 s), no device loss.
Predicting the card (temporary instance) adds about 0.14 s at startup, only when a DLSS mode is requested.

### Where the GPU time goes (NVIDIA RTX 5070 Ti, native 1440p)

Measured with `RECOMP_GPU_PROFILE=N` (two timestamps per draw of frame N) and `RECOMP_PERF=1`:
- mission intro frame: 1.58 ms of GPU; briefing frame (Fox's fur, holograms): 15.75 ms, spread over about ten
  materials, no outlier shader (main material 2.0 ms in 17 draws, fur depth prepass 1.9 ms, fur 1.8 ms, holographic
  fur 1.7 ms…). These scenes prevent 120 Hz at native 1440p: `render_scale` at 85 or 75 % is meant for them;
- removing `nonuniformEXT` from texture indices read from a constant bank: no gain on NVIDIA (15.75 → 15.65 ms),
  not kept;
- GPU thread: 2.3 to 5.3 ms of commands per frame, the CPU is not the limit. `RECOMP_PERF=1` now also prints this
  thread's time per kind of work ("GPU thread items").

### GPU thread: texture binding cache

In busy scenes (≈ 2,000 draws per frame) the GPU thread was the limit: 12.5 ms per frame, i.e. ≈ 75 fps instead of
120, of which 5.9 ms for texture binding alone (`RECOMP_PERF`, "draw: … textures"). Every draw re-bound all the
handles of its state, up to 64 per stage, with two locks, four lookups and a copy of the game's descriptors per
handle (≈ 2.8 µs per draw), although from one draw to the next they are almost always the same.

`bind_tex_c` and `bind_samp_c` (`vk_render.cpp`) now remember each full binding, per descriptor (texture × type) and
per sampler, with the pool, its generation (the game's registrations) and the current displayed frame. As long as
none of these change, the same handle does nothing. An entry drops when its descriptor is rewritten (`tex_write`,
including by a compute dispatch), when images are destroyed (`drop_images`) and when its image must be uploaded
again. The first binding of each displayed frame stays complete: check of sources rewritten by the game and last use
as before. Compute dispatches keep the full binding. `RECOMP_NO_BIND_CACHE=1`: no cache.

Measurement (same run, 1440p, 120 Hz): in busy scenes, ≈ 44,000 to 53,000 bindings avoided for 500 to 600 done
per frame; texture binding 5.9 → 0.8 to 1.0 ms per frame, GPU thread 12.5 → 6 to 7 ms; these sequences go from
≈ 72 to 102-121 fps. Run captures checked by eye (cutscenes, holograms, interface, portraits): nothing changed.

Two other steps of each draw, lightened the same way:
- *program*: it was copied on every draw (vector and strings) and its shaders looked up by name; it is now kept per
  program key and version (`g_progs`, version bumped by `nvnProgramSetShaders`), only when all its shaders are found:
  0.5 → 0.2 ms per frame;
- *pipeline*: the ≈ 600-byte key went through a byte-by-byte FNV hash; a key identical to the previous draw's reuses
  its pipeline, otherwise the hash runs on 8-byte words (pipelines are never destroyed, the hash only keys the
  in-memory table): 1.0 → 0.5 ms per frame.

GPU thread in busy scenes, overall: 12.5 → 5.2 to 5.7 ms per frame. Same run: median sample 118 fps (95.5 at the
start), none under 55.

### Scene-change hitches: texture uploads

**Measurement.** `RECOMP_PERF=1` now also prints, every 120 frames, the time of each step of packaged-texture uploads
(`texture uploads: … source … buffer … deswizzle … copy … hash … release …, staging free …; worst frame … ms`), the
staging pool and the deferred-release queue.

Test run (Corneria mission without a player, 1440p, 120 Hz, RTX 5070 Ti, same save copy): 3,294 uploads, 7.5 GB in
4 minutes; 28 of the 33 windows containing a frame over 40 ms owed it mostly to uploads, and the worst frame lasted
559 ms. Upload time: writing the source to the temporary file (texture_release) 30 %, deswizzle 23 %, hash 13 %,
reading back sources put aside 12 %, staging buffer creation and release 16 %.

**Fixes** (`vk_render.cpp`):
- *Deferred release* (`tex_release_later`, `tex_release_pending`): the temporary-file write no longer follows the
  upload; it is done at frame ends, 1 ms per frame (more as the queue grows). What exceeds the bound is released at
  once: 384 MB, 256 MB under 5 GB of available commit; the whole queue under 3 GB or when Windows refuses memory to
  the game. The source hash is compared again first: a source rewritten in the meantime is not released.
  `RECOMP_TEX_RELEASE_NOW=1`: old behavior. A first version emptied the whole queue under 5 GB available: it lost
  most of the gain, since this test PC, like the user's in game, goes under 5 GB available within the first minute.
- *Worker threads* (`Ouvriers`) created once, instead of 7 threads created and joined for every large texture.
- *Hash in 1 MB pieces*, computed in parallel with the deswizzle (same result from one run to the next; never kept
  on disk).
- *Staging buffer pool* (`transit_prendre`, `transit_rendre`): power-of-two buffers, mapped once, reused; at most
  128 MB kept (64 MB under 5 GB of available commit, none under 3 GB); 1,574 buffers reused for 1,602 created in the
  test run. `RECOMP_NO_STAGING_POOL=1`: old behavior.
- *Deswizzle* block by block in source order, fixed-size copies: ≈ 3 times faster on one core (0.93 → 2.9 GB/s), same
  bytes on 1,254 level and band shapes (test program).

**Result** (same run): worst frame 192 ms instead of 559; 120-frame windows containing a frame over 40 ms: 22
instead of 33; 90th percentile of the worst interval per window: 40 ms instead of 77; mean interval 9.53 ms
instead of 10.04; lowest sample 65 fps instead of 52 (with the binding cache above). Game commit peak at the end
of the run, when the test guard stops it: 8.9 to 10.3 GB depending on the run, against 9.2 for the reference
(the automatic player's path varies by ±1 GB). Left: reading back sources put aside (≈ 0.1 s per big scene
change), and the temporary-file write when Windows slows it down for the whole system (around 148 s in this run,
already 0.58 s in the reference): a single write cannot be cut.

Validation run with all of the night's changes, this time through the full 7 minutes (the guard did not stop it):
34 windows out of 368 with a frame over 40 ms (9 %, against 16 % before), 90th percentile 38 ms, worst frame
224 ms, median sample 116 fps, none under 55, commit peak 8.3 GB, no error.


## Screens with Windows display scaling: the game is DPI aware (2026-11-12, evening; not published)

Log of GitHub issue #10 (Igor4276, 1.0.3): a 2560×1440 screen set to 150 % in Windows, "display 2560x1440" but
"swapchain 1707x960" in borderless fullscreen. `recomp_main.exe` did not declare itself DPI aware (the launcher did):
Windows gave it sizes in points and stretched its window itself. The game's 1080p image was shrunk to 1707×960 by the
presentation, then enlarged to 2560×1440 by Windows: blurry. It is not the cause of his slowness (the Vulkan recording
thread, limited by his Zen 3 processor: 31 to 40 fps at 2,800 draws per frame).

* `host_main.cpp`, `dpi_compatible`, at the very start of `main` (before any window, before SDL):
  `SetProcessDpiAwarenessContext(DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2)`, failing that `SetProcessDPIAware()`.
  Log: `Windows display scaling of the main screen: 150 % (per-monitor DPI aware)`.
* Sizes are now in real pixels: in borderless fullscreen, the window covers the screen pixel for pixel (a 2560×1440
  swapchain in the example) and the game's image is enlarged only once, by the presentation.
* Nothing else changes for players. `resolution = auto` still chooses from the size in points (`present.cpp`,
  `gfx_screen_size`: pixels ÷ scaling), hence the same mode as before (720p for a 1440p screen at 150 %, 1440p for a
  4K screen at 150 %): switching to the real size would make the game heavier after an update, on laptops above all.
  The windowed-mode window keeps its apparent size (2/3 of the output, in points, multiplied by the scaling). At 100 %
  nothing changes: when too large, Windows shrinks it at creation as before (2560×1421 on a 1440p screen; a first
  version capped it at 90 % of the work area, 2211×1244, removed). On a scaled screen, Windows only shrank its height
  (3840×1421 on a 2560×1440 screen at 150 %, wider than the screen): it now fits the work area, frame included, with
  its proportions kept.
* `WM_DPICHANGED` (window moved to a screen with another scaling): in fullscreen, the window covers the new screen;
  windowed, it takes the rectangle suggested by Windows.
* `RECOMP_DPI=<dpi>` (tests) simulates a scaling (144 for 150 %) for these two choices.

Tests (test install, windowed, `scratchpad/chaine_dpi.sh`): the user's screen at 100 %: "100 % (per-monitor DPI
aware)", window requested 2560×1440 and swapchain 2560×1421 as before; `RECOMP_DPI=144` (150 % simulated):
`resolution = auto` → 1280×720 as on a 150 % screen before, window 2388×1343 (inside the work area, 16:9), no error.
Real scaling not tried: the user's screen is at 100 %, and that Windows setting is not one to change for a test.


## PlayStation, Switch Pro and Joy-Con controllers: SDL3 shipped, editable buttons (2026-11-12, evening; not published)

The user's request: add support for DualShock and DualSense controllers and for Switch controllers and Joy-Cons, and
add controller remapping, with a drawing of the Switch controller on which players choose the buttons to assign.

* **SDL3 was missing.** `input.cpp` could read these controllers through SDL3 since 1.0.3, but `SDL3.dll` was shipped
  nowhere: the user's log said "SDL3.dll not found", and only Xbox controllers worked (XInput). SDL 3.4.20
  (`SDL3-3.4.20-win32-x64.zip`, official page github.com/libsdl-org/SDL, SHA-256
  368bed8b24e44ad9ea372990814f2343fcfb9e468abb7f8f4a3bc146c7304752, zlib license), downloaded with the user's consent,
  is now a tool of `launcher/outils.py` (`outils/sdl3` folder): the full package contains it, and an update installs it
  (`maj.py` runs `outils.py` again). Notices: `licences/THIRD_PARTY_NOTICES.txt` (section 4) and
  `licences/SDL3-LICENSE.txt`; package text (`paquet.py`) updated.
* **Joy-Cons**: `SDL_JOYSTICK_HIDAPI_COMBINE_JOY_CONS = 1` (a pair forms one controller; SDL 3's default, written to
  say so) and `SDL_JOYSTICK_HIDAPI_VERTICAL_JOY_CONS = 0` (a single Joy-Con is held sideways). Switch 2 controllers:
  SDL 3.4 only reads them wired, and only when built with libusb; support is not assured with the official Windows
  build.
* **Editable buttons, game**: `Settings::pad` (16 entries, order `K_A` … `K_RIGHT`), keys `pad_a` … `pad_right` of
  `recomp.ini` (`[controller]` section, written by the launcher). Values: the controller input by position, as SDL
  names it (`south`, `east`, `west`, `north`, `leftshoulder`, `lefttrigger`, `start`, `back`, `dpad_up`…, `guide`,
  `misc1`, paddles, `touchpad`, `none`); by default the usual by-position layout. `input.cpp`: `entree_sdl` (SDL
  buttons, triggers past a quarter of their travel) and `entrees_xinput` (XInput controller without SDL: same
  settings). Sticks stay sticks. Log: "controller: N button(s) changed from the default layout".
* **Launcher, Controls page: KEYBOARD · CONTROLLER tabs.** The Controller tab draws a Switch-style controller with
  simple shapes (body and grips merged into one Direct2D geometry, ZL/ZR, L/R, sticks, D-pad, A B X Y diamond, + and −,
  capture and home as decoration). Each button can be clicked, on the drawing or in the list: the launcher then waits
  for a press on the player's controller (an input newly pressed since the wait began; Esc or a click: cancel) and
  gives it to that button; if another button had it, they swap. The ‹ › arrows of the list cycle through free inputs
  (no cascading swaps); DEFAULTS restores the by-position layout. The drawing lights up when a controller button is
  pressed, to see what each button does. Input names follow the connected controller (Xbox: A, LB, LT…; PlayStation:
  ✕ ○ □ △, L1, L2…; Nintendo: B, A, ZL…), "B / ○" without a controller. The CONTROLLER column of the Keyboard tab
  follows these settings. `manette.cpp` (new): SDL3 loaded by the launcher (same folders as the game) when the tab
  opens, stopped when it closes, during a build and when the game starts, so that controllers belong to the game alone.
  `LANCEUR_PAGE=manette` opens the tab (checks).
* Tests: launcher test build (another window class), `scratchpad/essai_manette_launcher.py`: 8 checks out of 8 (› on A:
  next free input `guide`, no swap; ‹ on ZR: `touchpad`; `[controller]` section explained; DEFAULTS; SDL3 loaded by the
  launcher), captures in French and English. Game (test install, `scratchpad/chaine_manette.sh`): SDL 3.4.20 loaded
  from `outils\sdl3`, "controller: 2 button(s) changed", unknown key reported, no error in 35 s. No controller was
  connected to the user's PC (SDL sees none): real presses on PlayStation, Switch Pro and Joy-Con controllers are still
  to be tried.
* **Drawing, 2nd version** (same evening, at the user's request, after four "overlay" models: filled controllers with
  flat shading; when asked, the answer was: the connected controller). It replaces the first drawing: the tab draws the
  player's controller, Switch Pro (also without a controller, and for a GameCube one), Xbox (and generic controllers),
  dark DualShock 4 (also for a PS3 one), light DualSense, Joy-Con pair, left or right Joy-Con alone held sideways
  (letters of their role outside). Drawings made by hand in `dessin.cpp` (Bézier paths written like SVG "d" strings,
  read by `chemin()` and kept as Direct2D geometries; no image, no brand logo). Each element is a physical input
  (`EntreePad`): it lights up when pressed (green fill and glow; paler for an input without an action), the sticks
  move with the controller's (`EtatManettes::axes`), a button given to an action can be clicked to wait for the press
  that replaces it, and the hover tag tells which Switch action it performs. `EtatManettes::type` (SDL type of the
  first controller) picks the drawing. `LANCEUR_MANETTE=<SDL type>` and `LANCEUR_APPUIS=<hex mask>` (checks) force a
  drawing and presses, also shown in the list.
* Tests: `scratchpad/essai_dessins_manettes.py` captures the seven drawings, then a Pro controller with four simulated
  presses (A, ZR, L, D-pad up): drawing and list rows lit. Not tested here: the hover tag (the real mouse is not moved
  during tests) and presses on a real controller (none is connected).
* **Assign by clicking** (same evening, at the user's request: remap by pressing the buttons. Without a controller
  switched on, a click on the drawing did nothing: only the ‹ › arrows changed the buttons.) A click on a button, on
  the drawing or in the list, makes it wait, with or without a controller: a press on the controller or a click on a
  button of the drawing (even an input that does nothing: capture, home, touchpad…) gives it that input; if it was in
  use, they swap. Clicking the waiting button again, Esc or a click elsewhere: cancel. Zones `Z_ENTREE0 + input` (one
  per drawn input; those that do nothing, only while waiting), `pad_entree_cliquee` (lanceur.cpp); help texts
  rewritten, the waiting button is named in them ("A: click the button on the drawing that should do it").
* Tests: `scratchpad/essai_remap_clic.py`, 9 checks out of 9 (A then B on the drawing: swap; A in the list then
  capture: A = misc1; Esc and a second click cancel; a free input is not clickable outside a wait; DualSense: ZR then
  touchpad); `essai_manette_launcher.py` still 8 out of 8; French and English texts fit on three lines.

## AMD FSR: FSR 4 and FSR 3.1 instead of the game's anti-aliasing (evening of 2026-11-12; not published)

The user's request: integrate "a version of FSR 3 and 4" for players without an NVIDIA card (and be able to try it on
NVIDIA too).

**Source.** AMD FidelityFX SDK 2.4.0 (28 October 2026), the first of the 2.x series with Vulkan support: FSR
Upscaling 4.1.2 (neural network) and FSR 3.1.6 behind one five-function interface (the "FSR API"). Eight files taken
from the official repository `GPUOpen-LibrariesAndSDKs/FidelityFX-SDK`, tag `v2.4.0`, each checked against the git
hash of the official tree (`scratchpad/telecharger_fsr.py`); both libraries carry a valid Authenticode signature from
Advanced Micro Devices. License: the SDK's license file puts these eight files (API headers and signed libraries) in
its MIT-licensed list; the rest of the SDK is under a more restrictive AMD license (binary only, no reverse
engineering), which covers none of the files taken here.
- API headers, unmodified: `runtime/third_party/ffx/` (same layout as `Kits/FidelityFX` in the SDK);
- `amd_fidelityfx_loader_vk.dll` (39 KB) and `amd_fidelityfx_upscaler_vk.dll` (36 MB): `outils/fsr/`;
- license: `licences/AMD-FidelityFX-SDK-LICENSE.txt`; reference copy of the eight files: `sdk/FSR-2.4.0/`, outside
  `recomp/`.

**In the game** (`runtime/os/fsr.cpp`, `fsr.h`). FSR takes exactly the place of DLSS: `dlss_taa` replaces the engine's
`taa_resolve` pass and `dlss_agrandir` its upscale, with the same images (compressed RGB color, inverted hardware
depth, motion vectors in pixels, jitter, history reset on camera cuts). The functions of `dlss.h` (`pret`, `evaluer`,
`menage`, `fonction_prete`, `description`, `echelle_dlss`, `couper`) hand over to FSR when FSR is the one in use;
`vk_render.cpp` hardly changes. On top of what DLSS needs:
- the camera planes and field of view, derived from the view-projection matrix already captured for camera cuts
  (`dlss_plans_camera`: near plane 1, far plane at infinity, 35 degrees in cutscenes);
- the frame time (host clock);
- the color declared perceptual (the engine keeps it as a square root): `FFX_UPSCALE_ENABLE_NON_LINEAR_COLORSPACE`
  and `FFX_UPSCALE_FLAG_NON_LINEAR_COLOR_SRGB` (`RECOMP_FSR_LINEAR=1`: declared linear, to compare);
- at Vulkan device creation, when FSR is requested: half floats, 16-bit integers, 16-bit storage and integer dot
  product enabled if the card offers them (FSR's shaders).
One FSR context per pair of sizes (render, output), recreated if they change; the old one is destroyed once the GPU
has finished the submissions that could still use it, like the DLSS features. Video memory of the FSR 3.1 context at
1440p: 222 MB in native mode, 134 MB in Quality, 103 MB in Performance.

**Settings** (`recomp.ini`, appended to an existing file; `settings.cpp`):
- `fsr = off | native | quality | balanced | performance | ultra_performance` (3D rendering at 100, 67, 59, 50 or
  33%);
- `fsr_version = auto | fsr3 | fsr4`: `auto` lets the API take the newest version the card accepts, including a newer
  version delivered by AMD's driver; `fsr3` and `fsr4` impose one (if it is not offered: automatic choice, logged);
- `fsr_sharpness = 0 ... 100`: sharpening added by FSR (RCAS pass), 0 by default;
- if `dlss` is requested too and the card is an NVIDIA RTX, DLSS is used;
- tests: `RECOMP_FSR`, `RECOMP_FSR_VERSION`, `RECOMP_FSR_SHARPNESS`, `RECOMP_FSR_DIR` (folder of the libraries),
  `RECOMP_FSR_DEBUG=1` (FSR's debug view, detailed messages).
Without both libraries (next to the game, in its `fsr` subfolder, in `<root>\outils\fsr` or
`<root>\recomp\outils\fsr`), the game keeps its anti-aliasing and `render_scale`, and the log says so ("fsr").

**Which version on which card.** The log lists the versions offered ("FSR versions offered for this graphics card").
On both cards of this PC, the GeForce RTX 5070 Ti and the integrated Radeon of a Ryzen 7 9700X, the list is "3.1.6,
2.3.4": FSR 3.1.6 is used. According to AMD's documentation, FSR 4 is offered on Radeon RX 6000, 7000 and 9000 cards
and on some Ryzen AI processors. **FSR 4 could therefore not be tested here**: the path is the same (same context,
same images), but only a player with one of those cards can tell whether it works.

**Launcher** (GRAPHICS page): two more rows, "FSR (AMD)" (Off, Native, Quality, Balanced, Performance, Ultra Perf.)
and "FSR version" (Automatic, FSR 4, FSR 3.1). The help line turns amber when FSR has no effect (DLSS takes priority)
or AMD's files are missing; 3D rendering follows the FSR mode as it follows the DLSS mode. Nine settings instead of
seven: row pitch 33 instead of 36.

**Tests** (test install, `scratchpad/chaine_fsr.sh`; Corneria mission played without a player from a copy of a save,
95 to 150 s):
- RTX 5070 Ti, 1440p, 120 Hz: FSR 3.1.6 Quality (1707x960 -> 2560x1440), Native and Performance (1280x720) with no
  error and no FSR message; median 120 fps in Quality and Performance, 111 in Native;
- full mission (7 minutes) in FSR 3.1.6 Quality on the RTX, libraries taken from the test install's `outils\fsr`:
  median 111.9 fps, minimum 66.1, no skipped draw, no error, 12 camera cuts reported to FSR; pictures of the mission
  looked at 100% (canyon, city, crosshair): sharp, no trails;
- DLSS Quality still fine after going through the facade; DLSS and FSR requested together on the RTX: DLSS is used;
- integrated Radeon, 1080p: FSR 3.1.6 Quality (1280x720 -> 1920x1080) and Native with no error, correct pictures (3.6
  to 8 fps: that is the limit of this small card, not a result to expect from a dedicated card);
- image compared with the game's anti-aliasing on a still shot of the briefing: same picture, slightly less fine
  contrast in Quality without added sharpening (edge energy 5.4 against 6.6), no artifact;
- launcher: `scratchpad/essai_fsr_launcher.py`, 9 checks out of 9 (keys written with their explanation, cycling
  through the versions, 3D rendering fixed by the mode, version greyed out when DLSS is in use), captures in French
  and English; without AMD's files in the install, the version is greyed out and 3D rendering stays adjustable, as
  in the game.

**What is left.**
- FSR 4 to be tried on a Radeon RX 6000 or newer (recent driver).
- Distribution: `outils.py` only knows how to download archives, and the SDK publishes no small one (the official
  archive is about 200 MB). Two ways: put both libraries (36 MB, MIT license) in the package, or teach `outils.py` to
  fetch two files from AMD's repository. `depot.py` does not take `runtime/third_party/ffx/LICENSE.md` yet (extension
  outside its list): the license is also in `licences/`.
- Default sharpening for the super resolution modes (0 today).

## Optimizations of the evening of 2026-11-12: draws, waits between game threads (not published)

The user's request: as many optimizations as possible for Vulkan, NVIDIA and AMD shaders and memory, while keeping
stability as much as possible.

**Method.** Always the same run (Corneria mission played without a player from a copy of a save, 1440p, 120 Hz, RTX
5070 Ti, `RECOMP_PERF=1`, the user's launcher open during all measurements), compared per range of draws per frame
over the first 300 seconds (`scratchpad/compare_perf.py`): in light scenes the game already holds 120 fps, everything
happens in scenes with more than 2,000 draws. New tool: a sampling profile (`scratchpad/echantillonner.py`: program
counter of the busiest threads about 400 times per second, symbols through `llvm-nm`).

**What the profile shows** (scenes with 2,500 draws):
- no thread is saturated: the game's worker threads are active about 43% of the time and asleep the rest (waits of
  the emulated kernel), the GPU thread about 55%;
- on the GPU thread, about 5% of the samples are clock reads: the timer of the `draw` steps ran even without
  `RECOMP_PERF` (seven reads per draw);
- `rt_lookup` (target of an indirect call, by binary search in the table of the 300,000 functions): about 3.5% of the
  active time of the game threads; growth of the command lists and locks of the NVN tables: about 2%;
- one thread of the NVIDIA driver (`nvgpucomp64.dll`) keeps a whole core busy during the entire sampling: this is the
  background recompilation already described in "Memory spikes in game", still without a remedy.

**Changes kept.** Each has its test variable to turn it off; `fast_rendering = false` in `recomp.ini`
(`RECOMP_FAST_RENDERING`) turns them all off at once, for a player who would see a defect after the update.
1. *Bank descriptor sets reused* (`vk_render.cpp`, `draw`; `RECOMP_NO_BANK_CACHE`). Every draw allocated two
   descriptor sets and wrote all its banks into them, allocating two vectors on the way. Per stage, the previous
   draw's set is now reused when the same shader finds exactly the same buffers; the blocks of bank 2 (texture
   handles, 0x680 bytes) and bank 0x18 are only rewritten into the constants ring when their content changes. Valid
   for one recording (`g_banques_gen`). The ring is used 3.5 times less (at most 1.0 MB per recording instead of 3.5).
2. *Dynamic state kept* (`Vk::Dyn`; `RECOMP_NO_DYN_CACHE`): viewport, scissor, stencil references and masks, blend
   constants and depth bias were never compared with their previous value (seven Vulkan calls per draw). Reset at
   every recording and after a DLSS or FSR evaluation.
3. *Texture stage skipped* (`LieEtage`; `RECOMP_NO_BIND_SKIP`): a stage whose shader, 192 handles, pool generations
   and binding-cache stamp are those of its previous draw, where every binding was already cached, and with no entry
   dropped since (`g_lie_evt`: descriptor rewritten, image to re-upload), no longer walks its handles one by one.
4. *Small things on the GPU thread*: the shader's name is no longer searched in the submission's batch at every draw
   (`note_shader`, `ShaderMod::lot`); the step timer only reads the clock with `RECOMP_PERF`.
5. *Recording of NVN commands* (`nvn_cmd.cpp`, `rec`; `RECOMP_NO_REC_CACHE`): every command of the game (about 36,000
   per frame in heavy scenes) took the lock of the command-buffer table and looked its buffer up; each thread now
   remembers the last buffer it wrote to, and a buffer reserves the size of its previous recording in advance.
6. *Indirect calls of the recompiled code* (`runtime.cpp`, `rt_lookup`; `RECOMP_NO_CALL_CACHE`): direct-mapped cache
   of 16,384 targets in front of the binary search, with a version counter per entry (lock-free reads).
7. *Active waiting between game threads* (`kernel.cpp`, `block`; `RECOMP_SPIN_US`): a game thread that has to wait
   (mutex, condition variable, wait on address) first watches for its wake-up for 50 microseconds without sleeping.
   This is the change that weighs most on the frame interval of heavy scenes, for about 3.5% more processor time per
   worker thread; enabled only with at least 8 hardware threads.

**Tried, not enabled.** *Partial submissions* (`soumettre_morceau`, `RECOMP_PARTIAL_SUBMIT=<draws>`): send the work
of a frame to the GPU every 512 draws while the rest is translated. Measured gain: 9.62 -> 9.36 ms in windows of
2,000 to 3,000 draws, nothing beyond. Too little to change the submission pattern of every player: the code stays,
turned off.

**Measurements** (median interval between two frames, and busy time of the GPU thread, per range of draws per frame):

| Run | 1,000 to 2,000 draws | 2,000 to 3,000 draws | more than 3,000 draws |
|---|---|---|---|
| baseline (start of the evening) | 8.71 ms (thread 5.56) | 11.56 ms (thread 7.27) | 15.35 ms (thread 11.45) |
| descriptor sets reused, dynamic state kept | 8.50 (4.60) | 9.50 (5.92) | 14.27 (10.27) |
| + game-thread caches, no active waiting | 8.57 (4.75) | 9.62 (5.82) | 13.39 (8.83) |
| + 50 µs of active waiting, texture stage skipped (settings kept) | 8.51 (4.54) | 8.80 (5.28) | 12.35 (7.75) |

That is 86 -> 114 fps in scenes with 2,000-3,000 draws and 65 -> 81 beyond 3,000. Steps of a draw, at about 2,600
draws per frame (ms per frame): descriptors 2.36 -> 1.17; vertices, dynamic state and draw call 0.97 -> 0.54;
pipeline 0.85 -> 0.67; texture binding 1.16 -> 0.90; total of the steps 5.77 -> 3.69. Below 1,000 draws per frame,
nothing changes (8.34 to 8.40 ms: 120 fps). Pictures of the runs compared by eye (cutscene, title screen, sea, canyon,
city): nothing changed.

**Memory.** No new saving this time. Peak committed memory of the test runs: 10.2 to 12.4 GB (11.4 for the
baseline), dominated as before by the spikes of the driver's compiler. The six 16 MB constants rings were not
reduced although they are used less: only one mission is measured. FSR, when enabled, takes 103 to 222 MB of video
memory at 1440p.

**Shaders.** No translated shader changed (a change in `shaders/` would make every player redo the shader step). For
AMD cards, the evening's contribution is FSR (previous section).

**Also tried, not kept.** 150 microseconds of active waiting instead of 50: 9.42 ms in windows of 2,000 to 3,000
draws, worse than 50 (the spinning threads get in the way of the others).

**Checks** (`scratchpad/chaine_controles.sh`, test install):
- DLSS Quality: ready, created, 120 fps; DLSS and FSR requested together: DLSS is used;
- stress: partial submissions every 32 draws (the caches valid for one recording drop dozens of times per frame):
  200 s of mission with no skipped draw and no error, correct pictures; same with FSR Quality;
- `fast_rendering = false`: "the rendering optimizations of 2026-11-12 are all off", no descriptor set reused, no
  stage skipped, active waiting at 0;
- integrated AMD card, 1080p: the game's anti-aliasing with partial submissions every 64 draws, and native FSR: no
  error, correct pictures.

**Full validation runs** (7 minutes, 1440p, 120 Hz, without `RECOMP_PERF`, default settings): median of the readings
112.8 fps (100.5 for the baseline at the start of the evening), minimum 62.9 (56.3), 43,800 frames instead of 39,600,
peak committed memory 9.8 GB (11.4), no skipped draw, normal exit. With FSR Quality: median 111.9, minimum 66.1, peak
10.6 GB.

**Other scenes** (`scratchpad/chaine_autres_scenes.sh`, default settings, 1440p, 120 Hz): Area 6 from the copy of
the user's save (two views), 150 s: median 120 fps, minimum 114.9; the same with FSR Quality: 120 / 118 (the small
view keeps the game's anti-aliasing, as with DLSS); new game (opening cutscene then training), 200 s: median 75.3
fps, minimum 39.4, against 76.0 and 37.2 in the control run with `fast_rendering = false`: these scenes are limited
by the GPU (fur, holograms), the optimizations change nothing there. No skipped draw and no error in the four runs.

**What is not verified.** Corneria serves as measurement; Area 6 and the opening cutscene as checks. Left: a
processor with fewer than 8 threads (active waiting is then off, the rest applies), the effect on a dedicated AMD
card, a game session by the user. The sources of this folder are those of the user's game: the launcher will offer
to relink it.

## Version 1.1.0: game location, desktop shortcut (issue #14), FSR and DLSS in the package (2026-11-13; not published)

**Requests of the user (2026-11-13).** The next version is called 1.1.0; GitHub issue #14 ("select where the recomp
will live", "a desktop icon") must be done before publishing it; AMD's and NVIDIA's DLLs are shipped "directly in the
project, like a normal game".

**Version number.** `recomp/VERSION` and the fallback number of `launcher/lanceur.h` are 1.1.0. The launcher reads
`VERSION` when it starts. A game built by 1.0.3 becomes "to update": the rebuild question is asked once, at the first
start (`lier` step only).

**Game location** (Settings page, "Game location" row, "Move…" button): `launcher/deplacer.py` (new), driven by
`lanceur.cpp` (`deplacer`, `finir_deplacement`, `abandonner_deplacement`, `deplacement_au_demarrage`, task
`Tache::Deplacement` shown by the Build page).
- The player picks a folder: empty or missing, the install goes there; otherwise it goes to a `SpaceAnimalsRecomp`
  subfolder. `deplacer.py --verifier` answers before the question asked to the player.
- Same volume: nothing to copy. The launcher closes, PowerShell renames the folder once the bundled Python has ended
  (it is in the folder, and Windows does not rename a folder with an open file), then restarts the launcher.
  Everything follows, the game copy too if it is in the folder.
- Other volume: everything is copied, dates included (the build steps already done stay done), and checked while the
  launcher shows the progress. Then the launcher closes, and the new folder's Python copies again what changed in
  between, deletes the old folder and restarts the launcher. The player's game copy is neither copied nor deleted: it
  stays where it is, and the launcher keeps reading it there.
- Nothing is deleted before the copy is complete. An interrupted copy (canceled, failed, launcher closed) carries a
  mark (`.deplacement_en_cours`): it is removed at once, or at the next start (`deplacement_vers` key of
  lanceur.ini). `--abandonner` only removes a marked folder, never the one the script runs from.
- Refusals, told to the player: source folder (never moved), destination inside the install, folder already in use,
  Program Files and Windows, path too long for the game's files (more than 259 characters, and longer than today),
  characters outside the Windows code page (same rule as `preparer.py`), not enough free space (size + 1 GB or 2%),
  game or launcher running.
- At start the launcher records its folder (`dossier` key of lanceur.ini): if it changed (by this button or by
  hand), the path of a game copy kept in the old folder is rebuilt.
- Check variables: `LANCEUR_ACTION=deplacer`, `LANCEUR_DEPLACER_VERS`, `LANCEUR_DEPLACER_CAPTURE`,
  `DEPLACER_FORCER_COPIE=1` (copy even on the same volume). Log: `%TEMP%\SpaceAnimalsRecomp-move.log`.

**Desktop shortcut** (Settings page): creates or removes `StarFox Remake [recompiled].lnk` on the desktop, to
`lanceur.exe` and with its icon (`lanceur.cpp`, `raccourci_creer`, `raccourci_basculer`). At start, a shortcut whose
target no longer exists (moved folder) is redone to this launcher (`raccourci_suivre`). Uninstalling removes it when
it leads to the install (`desinstaller.py`, `raccourci_bureau`). Checks: `LANCEUR_BUREAU` (another folder than the
desktop), `LANCEUR_ACTION=raccourci`.

**Uninstall: a 1.0.3 defect found on the way, fixed.** PowerShell started with `DETACHED_PROCESS` ends at once and
runs nothing. The end of the uninstall was handed to it that way: on a player's PC (bundled Python inside the
install), the install folder therefore stayed, with that Python's files. Seen with a Python placed inside a fake
install (`scratchpad/issue14/essai_python_dedans.py`): before, folder still there (10 files); after
(`NEW_PROCESS_GROUP | CREATE_NO_WINDOW`), folder deleted. The checks of `recomp/verif` use an outside Python and
could not see it.

**FSR and DLSS in the package.**
- `launcher/outils.py`: three "fichier" entries (one file taken as is from the publisher's official repository,
  SHA-256 checked): `fsr-loader` and `fsr-upscaler` (outils/fsr, FidelityFX SDK v2.4.0), `dlss`
  (outils/dlss/nvngx_dlss.dll, NVIDIA/DLSS repository, tag v310.9.16). The local DLSS file is the same as the
  official one (git hash compared through the GitHub API, without downloading it again). The full package contains
  them (`paquet.py` copies `outils/`); an update downloads them (`maj.py` runs `outils.py`), about 95 MB.
- The game also looks for `nvngx_dlss.dll` in `<root>\outils\dlss` and `<root>\recomp\outils\dlss`
  (`runtime/os/dlss.cpp`), and so does the launcher (`dessin.cpp`).
- Licenses: `licences/AMD-FidelityFX-SDK-LICENSE.txt` (renamed from `.md`: the package only takes `.txt` files),
  `licences/NVIDIA-DLSS-SDK-LICENSE.txt` (new), `THIRD_PARTY_NOTICES.txt` (sections 5 and 6: DLSS is proprietary
  software, under NVIDIA's license, not under the GPL), the package's instructions. `depot.py` and `paquet.py` also
  take the `.md` and `.txt` files of `runtime` (license of the FSR headers).
- What NVIDIA's license asks of the publisher (the user's decision, worth knowing): distribute the DLL under terms
  at least as protective (section 2.c), do not subject it to an open source license (4.e), no reverse engineering
  (4.a), and credit NVIDIA DLSS with NVIDIA's marks in the credits or about box (supplement, 7.1.b). Done here:
  license text and notice in the package, written mention; no logo.

**Checks.**
- `verif/essai_deplacement.py` (new, quick check `deplacement`): 44 conditions on fake installs (same volume, other
  volume with and without a game copy, refusals, abandon, resumed copy, game running).
- `verif/essai_desinstaller.py`: desktop shortcut removed, kept when it leads elsewhere. `verif/essai_rapport.py`:
  the `dossier` and `deplacement_vers` keys of lanceur.ini are anonymized in the bug report.
- `scratchpad/issue14/essai_launcher_i14.py`: 28 conditions with the test launcher in a fake install that has its
  Python inside (shortcut created, read, removed; moves; source folder; refusal); screenshots.
- `scratchpad/issue14/essai_reel.py`: the real test install (27,993 files, 4.48 GB, built game): there on the same
  volume in 13 s, back by copy in 162 s; same files, sizes and dates; `preparer.py --a-refaire` unchanged (nothing
  more to rebuild).
- DLSS Quality with the DLL only in `outils\dlss` (relinked test game): found there ("nvngx_dlss.dll in
  …\outils\dlss"), DLSS created (1707×960 → 2560×1440), 90 s of mission at 120 fps, no error.
- Not checked: a real other drive (the copy is forced on the same one: same code, only the "same volume or not"
  choice differs; that choice was read without writing anything to D:); the real desktop; real mouse handling
  (folder dialog, question); an update from 1.0.3 to 1.1.0 from end to end.

**Quick checks** (`verifier.py rapide`, 2026-11-13, 1:25 am): 11 of 14 pass. `sauvegardes` failed for an old reason:
the `.empreinte` mark that a backup copy receives counted in its hash, so the copy could no longer be found identical
to the save; `sauvegardes.py` (`fichiers`) now ignores it, and the check passes again. Left: `versions` (the
repository README still names 1.0.3; the root lanceur.exe is not rebuilt) and `maj`, which refuses any download
while an update must now fetch SDL3, FSR and DLSS: the check has to be adapted before publishing (failing since SDL3
was added). `launcher/lanceur.rc` is at 1.1.0.

**Issue #17 (crash against Andross in 1.0.3), analysis of 2026-11-13, nothing changed.** A read through a null
pointer in the game function main+0xb8b5620, most likely at main+0xb8b6700 (`ldrh w13, [x11, #0x68]`, x11 read back
from the stack). Probable cause, not proven: the "known limit" of `rel_restaurer` (`runtime/os/memory.cpp`), a page
committed then filled, which another thread can read as zeros during the fill. Planned fix: atomic restore (other
threads suspended during the commit and the copy). Details: shared notes, section 34.

**Issue #17, fix: atomic restore of the pages read back from the temporary file (2026-11-13, "yes, fix it"; not
published).** `runtime/os/memory.cpp`:
- `MondeArrete`: every other thread of the process suspended (NtGetNextThread, SuspendThread, then GetThreadContext,
  which only returns once the thread has really stopped) while a piece is committed and copied (`engager_copier`).
  During the stop: no lock, no log, no heap allocation. If Windows refuses the memory, the room is obtained elsewhere
  through the usual path, then swapped for the range during the stop.
- Forgotten pages and texture data read back (causes 0 to 3): always through that stop. A run of forgotten pages
  (2 MB at most) comes back whole at the first fault.
- Faulting write into old texture data (cause 4, more than a hundred per second on the player's PC): no stop, but
  `copier_sans_recouvrir` (word by word, only where the page is still zero): another thread's write is no longer
  overwritten by the old data.
- `RECOMP_NO_ATOMIC_RESTORE=1`: previous path. Log line "pages restored with the other threads stopped".

Measurements (Corneria mission, 1440p, 120 Hz, RTX 5070 Ti; stress: `RECOMP_COLD_SWEEPS=1 RECOMP_ZERO_SWEEP_S=2`,
5 minutes):
- before the fix, under stress: median 111.9 fps, 3,000 MB read back, no crash: the defect was not reproduced here;
- a stop for every 64 KB piece (first version, dropped): 54,901 stops, 72.7 s stopped out of 288 s, that is 1.32 ms
  per stop (83 threads), median 72.3 fps;
- kept version, under stress: 8,400 stops, 11.2 s, median 103.4 fps, correct pictures, no error;
- kept version, default settings, 7-minute run: normal exit, median 107.0 fps, minimum 53.9, 1,362 stops (1.7 s in
  total), no skipped draw. The day before, PC idle: 112.8; tonight the user was using the PC, and there is no control
  run in the same conditions: the gap is not attributed.

Limits: the player's crash is not reproduced, the fix closes the window by construction without proving it was the
cause; in cause 4, a concurrent reader of the old data can still see zeros for an instant; a stop costs 1.3 ms. If
these stops show in game: reserve the game memory as placeholders and put a page back by replacing a view that is
already filled.

**Issue #17, continued: hitches measured, restores grouped (2026-11-13, 2:20 to 3:40 am).** The user asked whether
this would create more stutter, then reminded that their PC is a large one and that small PCs matter. Measurement:
worst frame of each 120-frame window (`RECOMP_PERF=1`, `scratchpad/issue17/saccades.py`), runs alternating with and
without `RECOMP_NO_ATOMIC_RESTORE=1`.
- First version (one stop per 64 KB piece read back), 1440p, 120 Hz, 7 minutes, two runs of each: same frame rate
  (110 and 111 fps without, 112 and 108 with), as many windows with a frame over 20 ms (103 and 100 against 99 and 99)
  or over 40 ms (18 and 20 against 16 and 14), but the 99th percentile of the worst frame at 209 and 212 ms instead of
  111 and 105: the three or four biggest hitches lasted about 100 ms longer (1,341 and 1,350 stops, of which about
  1,100 faulting reads of texture data, 64 KB each).
- Fix: a faulting read brings back up to 1 MB at once (`REL_AVANCE`), 4 MB restore buffer (`REL_TAMPON`). Same run:
  213 stops (0.25 s in total), 99th percentile 112 ms, as without the fix.
- Simulated small processor (`scratchpad/issue17/chaine_petit_pc.sh`: game limited to 4 logical processors, active
  waiting off, 1080p, 60 Hz, 5 minutes, two runs of each): 60 fps everywhere; windows with a frame over 40 ms: 12 and
  15 without, 13 and 11 with; 99th percentile 115 and 124 ms without, 140 and 148 with (one or two windows per run,
  within the run-to-run spread: maximum 127 and 224 ms without); 210 and 208 stops of about 1 ms (74 threads). Not
  simulated: slower cores, less RAM, a slow disk, a modest graphics card.

**Black artifacts on explosions (reported by the user during the test runs, not found again).** Seen "at random",
once until a game over, then briefly, including during a run started with `RECOMP_NO_ATOMIC_RESTORE=1`: the fix of
issue #17 has nothing to do with it. Searched: contact sheets of six runs, two runs at two screenshots per second
(fire pictures sorted by `scratchpad/issue17/feu.py`), one run with `RECOMP_TEX_AUDIT=30` (no stale texture during the
fights; 36 object-less textures reported once, at the scene change). Nothing visible on these pictures; a screenshot
from the user or the time of an occurrence is needed. Remaining suspects: the binding caches of 2026-11-12
(`RECOMP_NO_BIND_CACHE`, `RECOMP_FAST_RENDERING=0` to rule them out).

**Issue #18: Microsoft's "Vulkan on Direct3D 12" layer picked instead of the driver (2026-11-13).** On an RX 9070 XT,
1.0.3 (last discrete card of the list) chose "Microsoft Direct3D12 (AMD Radeon RX 9070 XT)", in Vulkan 1.2, and the
precompilation crashed. `vk_render.cpp` (`carte_utilisable`, `choisir_carte`): a card without Vulkan 1.3, or whose
name starts with "Microsoft Direct3D12", is no longer picked automatically (only when named in full in recomp.ini);
the launcher no longer offers it (`lanceur.cpp`, `cartes_lister`). Checked by simulation
(`RECOMP_GPU_SET_ASIDE=nvidia`: the AMD card is picked, the "set aside" line is written; named card: honored), not on
a PC that has this layer.

**Issue #19 and issue #17: same probable cause, seen in the game code (2026-11-13, 3:50 am).** Issue #19 (end of the
tutorial, RTX 5070, 1.0.3): write at 0x68 at main+0xba23d88 (`strh w8, [x0, #0x68]`), x0 = null return of
main+0xb8bfde0. That function creates an object of the engine's render storage (`vspirv.render_storage.c`) for a mesh
particle (explosion debris) and the game does not check the return. Its allocator (main+0xb90aec0) returns null when
the pool is full, or when its header reads as zeros (empty free list, 0 items out of 0): what the non-atomic restore
produced when several threads touch at once a page put away for minutes. Issue #17 reads field +0x68 of the same kind
of object. The atomic restore covers this case; remaining assumption: that the pool was not simply full (nothing is
reproduced here). In 1.0.3, `cold_page_release = false` should avoid it.

**Game log without the user name (2026-11-13).** A recomp_run.log attached by hand to issue #19 showed the Windows
profile path. `runtime/os/host_main.cpp` (`masquer_profil`, in `vlog`) replaces that path with `%USERPROFILE%` in
every line; `RECOMP_LOG_PATHS=1` keeps them. Checked on a run: 5 lines concerned, no profile path left in clear.
`lanceur.log` still has to be handled the same way.

**Black artifacts, continued: textures rewritten by the game during play (2026-11-13, 4:15 am).** Four runs with
`RECOMP_TEX_AUDIT=30 RECOMP_FLUSH_LOG=1` (`scratchpad/issue17/chaine_audit.sh`): in each, 2 to 4 textures of
2048×2048 with no live object are rewritten in place by the game after their upload, and sent again by
`flush_recheck`; the audit caught 2 and 5 of them stale in between in two runs. The game never calls
`nvnMemoryPoolFlushMappedRange` (0 flushes). The re-upload is immediate when the source had been given back to Windows
(touched pages), but waits up to 30 frames when it had not (just uploaded, small, or under an import): the old content
is displayed meanwhile. A texture that still has a live object and whose source is not given back is never checked
again. Possible fix, not done: check the sources that are not given back at every frame (whole hash when small, a few
samples otherwise), with or without a live object. Link with the artifacts seen by the user: plausible, not
established (no screenshot of the defect).

**Blue patches on the ground in Corneria city: cause found and fixed (2026-11-13).** The defect confirmed by the user
("a ground texture problem at the checkpoint in the city") came from the shader translator, not from the runtime:
`glsl.py` translated `i2f` from an 8-bit or 16-bit source by always reading byte 0 of the word, whereas the
instruction picks the byte (0 to 3) or the half (0 or 1) with its `sub` field, which `sass.py` already decoded and
which `f2i` and `f2f` used.
- What it broke: projected decals (ground markings, cracks, craters, blast marks). Every lit material walks entries
  of 0x50 bytes (bank 11 of the fragment shader); the word at + 76 holds flags in byte 0 and the atlas LAYER in byte 2
  (`i2f` with `sub` = 2, instruction 0x1040 of `0ca80c10b8a37aae`). The translated shader therefore took the flags
  for the layer: a crack decal showed the atlas normal map as its colour (an embossed blue patch), a marking showed
  some other layer.
- The atlas: the game's texture 260, 1024×1024, 64 layers, BC7, filled by `nvnCommandBufferCopyBufferToTexture`. The
  game assigns layers on the fly, in an order that changes from one run to the next: hence a varying look, and the
  illusion of an intermittent defect or of a regression.
- Extent: 252 instructions in 202 stages out of 2,468 (196 fragment stages: every lit material, lit characters and
  lit effects included; 6 compute stages). The defect has been there since the first translation (captures of
  2026-11-11): 1.0.3 has it. It was not a regression of the evening of 2026-11-12, contrary to a first conclusion
  drawn from captures compared at the same frame number, hence at different places.
- Effect of an update: `recomp/shaders/*.py` changes, so the shader step is redone on the players' side (62 s of
  translation and 45 s of pipelines on the development PC), without recompiling the game.
- Fix: `glsl.py` shifts the read by `sub` × 8 bits (8-bit source) or by (`sub` & 1) × 16 bits (16-bit source).
  Verified on 2026-11-13 in the test game (1440p, 120 Hz): for the ground shader, only the line of instruction 0x1040
  changes (byte 2 instead of 0); the 2,388 shaders are translated again (still 80 stages not translated); a mission
  played unattended: at the city checkpoint, the white ground marking is back and there is no blue patch left
  (`issue17/avant_apres_point_controle.jpg`); further on ("Any day now, Fox"), the ground is the one Lichii shows at
  the same place: a white outline, grey cracks (`issue17/lichii_avant_apres.jpg`). Validation mission afterwards
  (10 min unattended, 61,200 frames): clean exit, 108.6 fps median, 54.8 minimum, no skipped draw, no missing shader,
  5.41 GB of memory at most (9.62 GB committed).
- Black artifacts on explosions (seen by the user on the 12th and 13th): a lead, not proven. The lit effect materials
  (debris, `vfx_lit_normals`, `vfx_rock_chunks_atlas_01_lit`) are among the 196 fixed shaders; with the old
  translation, an explosion decal, or a piece of debris inside a decal volume, received the wrong layer, and layer 0
  of the atlas is black. To be confirmed by playing; the `RECOMP_NAN_SCAN` counter had found no NaN, and the check of
  rewritten textures changed nothing.
- Same family, found by auditing the fields that `sass.py` decodes and `glsl.py` never reads
  (`issue17/champs_ignores.py`): half-precision `mufu` (the `f16` flag) was translated in single precision, the whole
  word read as an f32. The source is the half of the word picked by `sub` (bits 60 to 62, as for `f2f`), the result
  an f16 in the low half. Only one translated shader is concerned (`d38474b0c297f4ed`: four reciprocals of a radial
  blur of at most 8 steps); the 855 `lg2` / `ex2` pairs are in compute shaders that are not translated yet. The halves
  picked by `sub` (y, x, x, y) are the ones the shader's computation asks for, checked by hand.
  Fixed (`sass.py` decodes `sub` for `mufu`, `glsl.py` applies it), translated again and played (390 s: the opening
  cinematic and the mission up to the city): no crash, but this shader is used nowhere along that path
  (`RECOMP_SHADER_WATCH=d38474b0c297f4ed`: no line). Its effect on screen is therefore not verified.
- Other fields never read, with no known effect: `ftz`, `lanes`, `scalar` (always the same value), `bar` and `noinc`
  (code structure), `lea.sx32` (274 cases, compute shaders only), the rounding modes of `fmul` and `fadd`.
- Ruled out along the way, with evidence: the texture contents on the GPU at every detail level (identical to the
  game's memory, `gpu_niveaux.py`), handles and descriptors, the optimizations of 2026-11-12, the memory saver,
  synchronization with the GPU thread (`RECOMP_GPU_SYNC=1`: same copies), reads of the game copy, the save, the engine
  variables, NaN (`RECOMP_NAN_SCAN`: none over a mission).
- Method to keep: compare two runs at the same place, aligned on the time since the start of the campaign (second
  write of the save; the city checkpoint is at ≈ + 242.6 s), not on the frame number; read the translated shader
  early (`build/full/shader_cache/<hash>.frag.glsl`) and the fields that `sass.py` decodes while `glsl.py` ignores
  them. Tools: `scratchpad/issue17/` (`passages.py`, `point_controle.py`, `decal_dessins.py`, `i2f_selecteur.py`,
  `i2f_contexte.py`, `gpu_niveaux.py`, `frein.sh`, `lichii_isole.py`). Reference: Lichii as an isolated, portable copy,
  without touching the user's installation or save.

**Build memory (issue #24, 2026-11-13).** Under Linux with Proton, 31 clang compilations at once filled 31 GB and
Linux killed the build (three times, with no message: the "half as many tasks" retry of `preparer.py` only triggers
on "out of memory" or `MemoryError`). The number of tasks was only set at the start, at 0.4 GB per clang (measured
under Windows at -O1). Memory is now watched during the build: `preparer.py` starts `fullbuild.py` through
"`preparer.py --fullbuild …`" (`construction_surveillee`), which replaces its `Compilations` class with a subclass
(`compilations_surveillees`). The memory of each compilation is sampled twice a second (`memoire_processus`); at most
8 compilations until one has been measured; after that, one more only if free memory, minus 2 GB, covers it and the
compilations younger than 15 s at the largest measured peak; at least one always runs. The log says "compilations: up
to N at once, up to X GB each, free memory at the lowest Y GB" per module. Measured under Windows at -O2: up to
0.44 GB for an `sdk` batch (37 objects in 109 s, 15 at once). Not verified: Linux, and a full build.
`fullbuild.py` itself is NOT modified, on purpose: it is part of the signature of the "recompiler" step, and a single
changed byte makes that step run again for every player at update time (109 s on 16 threads with nothing to compile,
measured; much longer on a small PC). A first draft modified it: `verifier.py`, check `maj`, showed it ("refera :
recompiler, lier, shaders"). The day `fullbuild.py` changes for another reason, move this code back into it.

**Check of rewritten textures (case 5): speed regression found and fixed (2026-11-13).** Case 5 of `flush_recheck`,
added the night before, recomputed a fingerprint at every frame for every bound texture whose source stays in memory.
`mem_valid` asks Windows (`VirtualQuery`, ≈ 25 µs outside its small cache): with `texture_release = false` (every
source stays), 81 fps median instead of 120 over 100 s, minimum 10, then under 10 fps in a mission. The fingerprint is
now recomputed every 30 frames per texture (`EPARSE_PERIODE`, spread by the address): a texture rewritten in place
without having been given back to Windows is sent again at most 30 frames later, like case 3. Case 4 (source given
back then touched under a live object) stays immediate.
Cost after the fix, default configuration (`scratchpad/issue17/chaine_revue.sh`, eight 5-minute runs, with then
without `RECOMP_NO_TEX_RECHECK=1`): simulated small PC (4 logical processors, 1080p, 60 Hz) 60.0 fps median in all four
runs, windows with a frame over 40 ms: 11 and 10 without, 13 and 16 with, 99th percentile of the worst frame 131 and
123 ms without, 128 and 126 ms with; 1440p at 120 Hz: median interval 8.67 and 8.48 ms without, 8.61 and 8.44 ms with.
No measurable cost. The user saw the black artifacts in runs with and without this check (5:25 pm and 5:31 pm): it
does not fix them.

**`verifier.py` checks (2026-11-13).** `rapide`: everything passes except `versions` (the `lanceur.exe` at the root is
the user's, at 1.0.3: it will be rebuilt at install time). Three fixes:
- `maj` refused any download, whereas a 1.0.3 → 1.1.0 update adds SDL3 and the FSR and DLSS DLLs (96 MB). It now puts
  the archives of those tools in `outils/_archives` beforehand (taken from the package or from the checks' cache),
  still refuses any other download, and expects exactly those extra tools in `outils/`. The download addresses are not
  tried.
- The full package carried `outils/fsr/LICENSE.md` and `README.txt`, which an update does not install: `paquet.py` now
  keeps, for a tool made of single files, only those files (the licence is in `LICENCES/`).
- `depot` refused two comments that quoted a profile path as an example (`lanceur.cpp`, `host_main.cpp`): reworded.

**Diagnostics added (2026-11-13), no effect in normal play.** `RECOMP_VK_DEBUG=N1,N2,…` (a list of frames) also gives
the NVN view and the sampler of every bound texture; with `RECOMP_DBG_TEX_DUMP=part1,part2`, the draws of the named
materials dump into `tex_dump/` the source memory of their textures, their readback from the GPU (every level of a
plain texture, level 0 of every layer of an array) and the first 24 words of their uniform buffers;
`RECOMP_DBG_UBO_DUMP=11,16` adds the whole contents of those banks. `RECOMP_COPY_ARRAY_LOG=1`: every copy into an
array texture. `RECOMP_GPU_SYNC=1`: the game waits for the GPU thread at every submission (very slow).
`RECOMP_NAN_SCAN=n`: counts the NaN or infinite pixels of floating-point targets every n frames;
`RECOMP_NAN_MINMAX=1`: an experiment, min, max and clamp that drop NaN (nothing shows that it fixes anything).
`svc_fs.cpp`: a failed read of the game copy is logged ("game data read FAILED"); it used to zero-fill the memory
silently. `nvn_exec.cpp`: `CopyTextureToBuffer`, never executed, is logged if the game emits it.
`RECOMP_SHADER_WATCH=hash,hash`: the draws that use those shaders (frame, material, first target), the first time and
then every 600 frames.

## All 2,468 shader stages translated: tensor cores, the last fragment shader (2026-11-15/16; not published)

### Starting point

- The README counts 2,388 of 2,468 stages translated.
- Locally, 2,309 stages come from the romfs packages, and 2,308 of them are translated.
- The game creates 72 compute stages that are translated and 59 that are not. The untranslated ones use the opcodes
  `0x83b` (x1,358), `0x237` (x2,492) and `0x23c` (x81). The stage `f979ce45bdf2392a` is also untranslated.
- With NDSR allowed (`render.ndsr_allowed`), the game creates 28 more stages. 20 of them are network computes using
  `0x23a`, `0x240` and the LDSM `.trans` form.

### Method

There is no CUDA toolkit on this machine. The NVIDIA driver's own `nvcuda.dll` provides the CUDA driver API
(`cuLinkCreate`, `cuLinkAddData` with PTX, `cuLinkComplete`). It compiles hand-written PTX to SM 8.6 code for the
RTX 3080. Comparing the instruction words gives the encodings, and running the kernels gives the hardware results.

The tools are in the local `.local/tc/` folder, which is not part of the repository:
- `tcprobe`: PTX to cubin, run.
- `vkrun` and `vkrun2`: Vulkan compute runners.
- `tcref.py`: reference model.
- `glsl_vs_hw.py`: GLSL helpers compared with the hardware.
- `difftest.py`: the whole translator compared with the hardware. A CUDA kernel's machine code goes through `sass.py`
  and `glsl.py`, runs on Vulkan, and is compared with the same code run by CUDA. The CUDA source is compiled with the
  local LLVM clang, using `-x cuda --cuda-device-only -nocudainc -nocudalib`.

### Decodes

Only these exact forms are accepted. Anything else stays untranslated.

- `0x237`, bits 72-104 = `0x405c`: IMMA.16832.S8.S8 (`mma.m16n8k32.row.col.s32.s8.s8.s32`, no satfinite).
- `0x23c`, bits 72-104 = `0x0008`: HMMA.16816.F16 (`mma.m16n8k16.row.col.f16.f16.f16.f16`).
- `0x83b`: LDSM.16.M88 or .MT88 (`ldmatrix.m8n8.x1/.x2/.x4[.trans].shared.b16`).
  - Bits 72-73 give the log2 of the matrix count. Bit 78 is `.trans`.
  - Bit 91 and bits 32-37 give a uniform register added to the address. This is CUDA's form, not the game's.
- `0x23a`: MOVM.16.MT88 (`movmatrix.m8n8.trans.b16`).
- `0x240` with Rb = RZ and `!PT`: HMNMX2 `max.f16x2(a, 0)`, the network's ReLU.

Operands: Rd is bits 16-23, Ra 24-31, Rb 32-39, Rc 64-71.

### Emulation

`glsl.py` emulates these instructions through `TENSOR_AIDES` and `HRELU_AIDE`. Each lane holds its fragment as in
PTX's mma and ldmatrix layouts, gathered with `subgroupShuffle`. The warp lane is `gl_SubgroupInvocationID & 31`,
which is also correct with 64-wide subgroups.

### HMMA.F16 semantics

These were measured with constructed rounding-tie cases. The hardware behaves as follows:
- The k dimension is processed in two halves: k = 0-7, then k = 8-15.
- In each half, the accumulator and the 8 products are aligned on the largest nominal exponent E. For a product, E is
  ea + eb, taken before normalization. For the accumulator, E is its own exponent.
- Every term is truncated toward zero at 2^(E-24).
- The sum is then exact, and it is rounded to nearest even into f16.
- NaN results are the canonical `0x7fff`.

NVIDIA's shader compiler folds `unpackHalf2x16(packHalf2x16(x))` into `x`. The f16 rounding is therefore done with
integer code (`f16rne`).

### Results

All results are bit-exact against the RTX 3080:
- IMMA: 2,048 of 2,048 words.
- HMMA: 1,024 of 1,024 random words, plus 15,360 of 15,360 adversarial halves (wide exponents, cancellation,
  overflow), plus random-bit inputs including NaN.
- LDSM: 3,584 of 3,584 words. LDSM.T: 1,792 words.
- MOVM: 256 of 256 words.
- ReLU: checked on all 65,536 f16 values.

Through the whole translator (`difftest.py`):
- Every single-op kernel passes.
- A 4-warp mini network passes at 512 of 512 words on 4 seeds. It uses shared-memory tiles, barriers, a run-time
  loop, LDSM, LDSM.T, MOVM, 5 HMMA sites (more than 4: the shared block), ReLU and HADD2.

### Code size

A network has up to 384 HMMA. Copied inline, the driver's compiler crashed or ran out of memory on the 4 largest
networks. The precompile isolated them into `shaders_exclus.txt`.

Shaders with more than 4 HMMA (`HMMA_EN_LIGNE`) now share one HMMA block, placed at the head of the block chain
(`HMMA_PC = 0xfffffff0`):
- Each call site stores its operands in `HA`, `HB` and `HC`.
- It stores its return label in `hret`. The label is pc + 8, never an instruction address.
- It then jumps to the block, which returns within the same pass.

`059b307b6448e8a1` now compiles in under 5 s. All 2,468 pipelines are prepared in 42 s, with no exclusion.

### f979ce45bdf2392a (color_plot_draw.frag)

This is the only graphics stage in the game that reads driver bank 0. It loads its storage buffer with LDG at the
64-bit address in `c[0][0x5b0]`. Graphics control sections carry no bank-0 layout, and the NVN driver is not in the
game. The runtime therefore:
- places at `0x5b0` the single storage buffer bound to the fragment stage;
- builds the GTAB window table (`glob_table`), now shared with the computes;
- skips and logs the draw if zero or several slots are bound.

The draw is never executed in normal play.

### Fixes found by difftest.py

- `IMAD.WIDE` with a constant-bank C operand read only 32 bits. No game shader uses that form.
- The LDSM helpers were emitted without shared memory (`SMEM`) in shaders that have none.

### Console upscalers

Test switch: `RECOMP_CONSOLE_UPSCALE=ndsr|dlss` (`svc_fs.cpp`, off by default). `RECOMP_CONSOLE_SCALE` overrides the
scale.

- `dlss`: runs at 60 fps, but dispatches no tensor shader. The runtime replaces the console's DLSS evaluation.
- `ndsr`: the network `059b307b6448e8a1` runs every frame. Two runtime bugs were fixed on this path:
  - Its output target is `RGBA8_SRGB`, which Vulkan cannot bind as a storage image, so the binding was dropped. With
    the switch on, sRGB images get `VK_IMAGE_CREATE_EXTENDED_USAGE_BIT` and a UNORM storage view, because the network
    stores without sRGB encoding.
  - `nvnCommandBufferPushComputeConstants` is called as `(0, 0, 0x48, data)`, a form that was not recognized. Its 18
    inline words arrived empty.
  - The last cause of a wrong image (fine vertical stripes, saturated colors): the network's final `TEX` (545
    instructions in the 20 NDSR stages, none in the played shaders) sets bit 79, `.F16`: the result is packed half
    floats, (r, g) in Rd and (b, a) in Rd2. Bit 79 was ignored and three 32-bit floats were written. Found by
    bisection: with every HMMA result forced to zero, the output was the same garbage, so the fault was outside the
    tensor math. Measured on the RTX 3080 (PTX `tex`/`tld` `.v2.f16x2`, a CUDA texture object, `tcprobe runtex`): bit 79
    is the only bit that changes, word 0 = (r low, g high), word 1 = (b low, a high), for TEX and TLD. Only the 20 NDSR
    stages change.
- Result: NDSR works. The 960×540 render is upscaled to 1080p by the console's own network, and the tutorial flight
  looks right (close to native 1080p, slightly softer). With the emulated HMMA it ran at 12-15 fps.

### HMMA on the GPU's tensor cores (VK_KHR_cooperative_matrix)

- The RTX 3080 driver offers cooperative matrices of shape M16 N8 K16 with f16 A, B, C and result (and M16 N8 K32
  int8), exactly HMMA.16816.F16 (and IMMA.16832). `COOPMAT_AIDES` (`glsl.py`): each lane stores its A, B, C fragments
  into a per-warp scratch (A 16×16 by rows, B 16×8 by columns, C 16×8 by rows, 256 words), then `coopMatLoad`,
  `coopMatMulAdd`, `coopMatStore`, and reads its D fragment back. The scratch lives in `SMEM` after the program's own
  shared memory (control word `0x64`; 48 KB is NVIDIA's limit); if it does not fit, no variant.
- Bit-exact against `mma.sync`: 10,240/10,240 halves (random bits with NaN, moderate, wide exponents, cancellation),
  and the mini network through the whole translator at 512/512 on 4 seeds (`difftest.py --cm`).
- `shaderc.py` writes a second file `<hash>.cm.spv` for every stage with HMMA (26: the 20 NDSR networks and 6
  game-created computes). The runtime (`vk_render.cpp`, `g.coopmat`) enables the extension when the GPU has it,
  native 32-lane subgroups, half floats and that exact shape, and then loads the `.cm.spv` files; otherwise the
  emulated `.spv`. `RECOMP_NO_COOPMAT=1` forces the emulation. Startup enumeration and the pipeline signature skip or
  only hash the variants.
- In the variant, every HMMA site is inline (the shared HMMA block of the emulation is not needed: each site is short).
  First attempt with the shared block: only 15-17 fps, because each of the 384 HMMA per thread was a pass of the block
  chain. Inline: the network shader has no dispatch loop left, all pipelines compile in 9 s.
- Half floats (`shaderFloat16`) were only requested for FSR; the tensor-core path now requests them itself.
- Result: NDSR at a steady 60 fps on the RTX 3080 (tutorial flight, 960×540 render to 1080p), image unchanged; with
  simultaneous stereo (SBS) too, 60 fps, disparities as without NDSR (Arwing +2 px, background +29 px, HUD 0).
  `RECOMP_CONSOLE_UPSCALE=ndsr` stays an opt-in test switch.
- `RECOMP_HMMA_EN_LIGNE=n` (translation time) changes the inline limit of the emulated HMMA (default 4), for
  measurements.

### Regression

The 2,380 previously translated stages give byte-identical GLSL and SPIR-V.

## Leia SR output: a Vulkan renderer feeding the SDK's DX12 weaver (2026-11-16; not published)

`stereo = leia` (launcher: **3D mode → Leia SR (eye tracking)**) targets the eye-tracked lenticular displays. The
panel owner's checklist is `docs/LEIA-SR.md`.

### Constraint

Leia's SR SDK 1.34.10 only has weavers for DX9/10/11/12 and OpenGL, while the game renders in Vulkan.

The author's other ports use one pattern: an optional loader DLL built with MSVC against SR-lib, a small C interface,
and delay-loaded SR DLLs. These ports are `vf2_leia_sr.dll` (verified on panels, 2026-10-05), `conker_leia_sr.dll` and
the Starwing presenter. All of them render in Direct3D 12 and hand the weaver their own device.

The release package's slimmed GCC also must not pick up the D3D12 headers.

### Design

`sar_leia_sr.dll` (`recomp/leia/sar_leia_sr.cpp`, built by `recomp/leia/construire.py`) does all of the Direct3D 12
work:
- a device on the adapter whose LUID Vulkan reports (`VkPhysicalDeviceIDProperties`), and a direct queue;
- the pair (2W × H) and the woven image (W × H), `B8G8R8A8_UNORM` committed resources with `D3D12_HEAP_FLAG_SHARED`,
  kept in COMMON between weaves;
- a shared fence;
- the weave itself, with the same SDK calls as the verified ports.

The game (`vk_render.cpp`, `LeiaPont`) imports the two NT handles as Vulkan images (`VK_KHR_external_memory_win32`,
dedicated allocation) and the fence as a timeline semaphore (`VK_KHR_external_semaphore_win32`, `D3D12_FENCE_BIT`).
The interface is `runtime/os/leia_sr_abi.h`, version 1: `create(luid, hwnd)`, `resize(w, h)`,
`weave(wait, signal)`, `destroy`, `set_log`. The module's `[LeiaSR]` lines go to the game's log.

Per frame, in `present()`:
1. `stereo_presenter` composes the full pair, each eye at window size, into an sRGB staging image. This writes the
   same bytes as the normal presentation.
2. A bit-exact `vkCmdCopyImage` copies it into the shared UNORM pair.
3. The pair is released to `VK_QUEUE_FAMILY_EXTERNAL`.
4. The submission signals the fence at n. It also waits for the previous weave, so the pair is only rewritten once
   it has been read.
5. The module waits for n on its D3D12 queue, transitions COMMON → SRV / RTV, weaves, transitions back, and signals
   n + 1. It signals even when the weave fails.
6. The presentation submission waits for n + 1. It copies the woven image, bit-exact again through an sRGB staging
   image, into the swapchain image and presents.

The weaver is destroyed on both exit paths (`WM_CLOSE` and the guest's ExitProcess) so the panel returns to 2D.

### Failure paths

Without the module, the VC++ runtime, Win32 interop, the SR runtime or a working weave, the game logs the reason
once and presents the plain side-by-side pair: `stereo_presenter`, with the Leia output treated as SBS.

### Checks (RTX 3080, title screen, simultaneous stereo)

- `SAR_LEIA_SIMULATE=1` with `RECOMP_LEIA_DUMP=1500`: the woven image is the pair's left eye left half beside its
  right eye right half, with max difference 0 on both halves. This covers the whole Vulkan → D3D12 → Vulkan path.
- The pair's eyes match the eye snapshots (mean brightness within 0.1, so the gamma is unchanged).
- 60 fps.
- Without the SR runtime, `CreateSRInterfaceDX12 hr 0x80004002` (as on the Starwing tester), then side by side at
  60 fps. Without the module, side by side at 60 fps.
- SBS packing is unchanged.
- The module's normal imports are only the C++ runtime, `d3d12` and `dxgi`. `SimulatedRealityCore`,
  `SimulatedRealityDirectX` and `SimulatedRealityFaceTrackers` are delay-loaded.

The real weave on a panel is not checked yet.

## Stereo: scene cuts, convergence stability, transparent objects (2026-11-16, evening; not published)

From a user report on the intro: a depth pop at each scene load, and the hologram globe of the hangar appearing as a
second, out-of-step globe. Diagnosed per frame with `RECOMP_STEREO_CONV_LOG=1` and `RECOMP_STEREO_TRANSP_LOG=a-b`.

### Scene cuts

The first frames of a new shot kept the previous shot's convergence. At the hangar cut that was the title's 4,000
units, snapped to 108 three frames later.

- The eye separation (`g_st.gain`) is now 0 from the cut until the new shot's first measurement is applied (at most
  45 frames), then ramps back over 15 frames.
- A shot without depth starts from the default convergence.

### Stability

- The target is the median of the last 5 measurements (one-frame near-depth flashes in the hangar).
- At most 3 % change per frame within a shot.
- A pop-out limit taken from the nearest depth samples was tried and removed. The samples come from the left eye's
  prepass, whose camera offset scales with the convergence, so the limit fed back on itself and oscillated.

### Right-eye twins

A new twin starts as a copy of the original image, not neutral grey.

### Transparent objects

Holograms, glass and effects write no depth, so the prepass measurement can't see them.

- Every vertex shader gets an optional epilogue (`MESURE_SOMMETS` in `glsl.py`; the translated body is renamed
  `sar_principal()`). It runs only when the runtime pushes a buffer device address (vertex push constant on the
  shared pipeline layout). Each vertex in the centre of the screen stores its view distance with an atomic minimum
  and counts itself.
- The runtime measures transparent main-view draws in the left eye: depth test on the prepass depth, no write, not
  EQUAL, main camera block.
- The nearest object with at least 24 vertices in the centre, median of the last 5 measurements, caps the convergence
  at its distance × pop-out.
- Measured every frame for 30 frames after a cut, then every 4th frame.
- Hangar: convergence 9.85 (globe front surface at 7.88 × 1.25), both eyes identical. Frame rates unchanged.
- Only the 1,137 vertex shaders change; fragment and compute shaders are byte-identical.

## Stereo: water reflections, mirrored cameras (2026-11-17)

Corneria draws its water reflections in a separate 960×540 pass (`m_reflection_card`, cliffs, buildings, the water
line) with its own camera block: the main projection, and the main view mirrored about the water plane
(V_reflection = V_main · S, S = world z → −z). The water shaders (`water.shader`, `water_far2`,
`corneria_subsurface_water`) sample that texture in screen space. The pass used to be drawn once for both eyes, so
the reflections had no parallax and sat near the screen plane, in front of the far ocean.

- `stereo_bloc_miroir`: a camera block at binding 4 with the projection of a main block and a view rotation of
  negative determinant is a mirrored camera. Checked once per frame and address.
- It gets the main per-eye patch (`stereo_corriger(…, principal = false)`): Tx(−e) commutes with the mirror, so
  Tx(−e)·V_main·S = Tx(−e)·V_reflection. The main view's state (cuts, convergence, gain) is left alone; the block's
  own cut flag (word 434 = 0) zeroes the offset.
- Binding it makes the operation strong (`stereo_banque`), so the reflection pass is replayed for the right eye into
  twin images, and each eye's water reads its own reflection.
- Check: a sea stack at +90 px; its reflection matched weakly before (r 0.52, several peaks: the eyes disagreed) and
  cleanly after (+74 px, r 0.72; waves pull it toward the surface). Corneria 56–60 fps. The intro and the tutorial
  have no mirrored camera.

## Stereo: wingman markers at their wingman's depth (2026-11-17)

The green arrow and name over a wingman ("SLIPPY") are interface draws (`vui.frag`, `vui_distance_field_text`): a
fixed layout moved by a per-draw translation that the game computes by projecting the wingman. They used to get the
interface depth, far in front of the wingman.

- Interface blocks (bound at 0, 76 words): words 0-1 are the offset in normalized coordinates, (−1, 1) for the fixed
  interface; words 8-9 the pixel → NDC scale. A moved draw has another offset. Its centre is the centre of its vertex
  box (`vui_boite`, attribute 0 read from the game's memory) through that transform.
- Object blocks (bound at 1, 76 words): words 0-3 rotation, 4-6 world position, 8-10 scale; words 16 onward the
  previous frame's transform.
- `reperes_noter`: in the main view (left eye), every Arwing drawn (`playable_vehicles/arwing/materials/`) records its
  position projected with the original main camera block: a point on screen and its view distance.
- `reperes_decalage`: a moved interface draw takes the parallax of the nearest projected Arwing within 9 % of the width,
  k · (1 − conv / z) in NDC (the geometry's own parallax, see `stereo_corriger`); otherwise the interface depth.
- Check (Corneria, frame 8100, strength 5 %, interface −2 %): Slippy's ship +77.9 px, its arrow +77.2 px, its name
  +77.9 px; the fixed interface stays at −38 px. No match in the intro or the tutorial. Matched depths 1,066 to 3,607
  units (wingmen; the player's Arwing is at about 450).
- `RECOMP_STEREO_PROBE` now also prints each interface draw's vertex box.

## Stereo: frame rate in Corneria City (2026-11-17)

Entering Corneria City, 3D fell to 33–35 fps for about 15 seconds while 2D held 60. The GPU profiler
(`RECOMP_GPU_PROFILE=9250`) gave 9.4 ms of GPU work for 6,608 draws: the frame was CPU-bound. `RECOMP_PERF` put
18.9 ms per frame in "descriptors": `stereo_banque` hashed the whole 1,776-byte camera block with byte-wise FNV
(≈ 1.4 µs) at every camera bind, ≈ 12,600 binds per frame there (two stages, both eyes); 2D never calls it. It also
kept one copy per block and threw it away at every eye switch.

Now one corrected copy per block and per eye, with the original content saved next to it and compared with `memcmp`
(≈ 50 ns). Copies are still rebuilt at every recording (`g_banques_gen`), so convergence and fades keep updating.
Same run: descriptors 2.4–4.6 ms per frame, lowest point 51.8 fps (was 33), 60 elsewhere. What remains is the city's
draw count (≈ 6,200 per frame for both eyes, the recording thread busy ≈ 15 ms of 16.7) and one texture-streaming
hitch as the city loads, which 2D has too.

## Stereo: frame rate in conversations (2026-11-17)

Conversation scenes ran at 42–50 fps in 3D (2D 60). Unlike Corneria City, these are GPU-bound: the GPU took as long as
the frame. `RECOMP_GPU_TIMES=a-b` (new) logs, for each frame in the range, the GPU time of its command buffers (two
timestamps per buffer, read when the slot is reused, so the frame pacing is unchanged) and the interval between
presents. Measured at 1920×1080 per eye, interlaced, borderless (the user's setup; `RECOMP_HIDDEN_FULL=1` sizes a
hidden test window to the screen):

| GPU ms per frame | 2D | 3D before | 3D after |
|---|---|---|---|
| General Pepper (intro) | 11.0 | 23.6 | 17.5 |
| Cockpit talk (tutorial) | 9.5–9.9 | 20.2–22.5 | 15.2–16.5 |

Shadows, volumetric fog and the 394 shadow-pass draws were already shared by both eyes; the per-pixel shading of the
materials doubled (main 3.4 → 6.9 ms, Fox 1.4 → 3.0, fur 1.5 → 3.0). Two changes:

- **Interlaced packing in five transfer commands.** The interlaced output copied each screen row with its own blit
  region: 2,160 regions per frame at 1080p, ≈ 2.5 ms of GPU (interlaced 23.3 ms against side by side 20.8 in the same
  scene). Now, when the eyes are presented pixel for pixel (`entrelace_rapide`): per eye, one nearest blit picks that
  eye's rows into a half-height image in the screen format, one copy writes them to a buffer with a two-row pitch
  (`bufferRowLength` = 2 × width), and one buffer-to-image copy writes the screen. Checked against full-resolution eye
  snapshots of the same frame (`RECOMP_STEREO_PACK_DUMP`): every row matches its eye (mean difference 0.08, the sRGB
  rounding of the dump), 1.1 against the neighbouring row, eye swap and window parity honoured.
  `RECOMP_STEREO_ROWBLIT=1`: the per-row blits, for comparison.
- **Shading rate matched to the output.** Interlaced and top-and-bottom show each eye on every other row,
  side by side and cross-view on every other column. The 3D passes of each eye (depth bound, a stereo target at least
  as large as the main view) now shade at 1×2 or 2×1 pixels per sample (`VK_KHR_fragment_shading_rate`,
  `stereo_taux`); depth, coverage and the depth test stay per pixel, and each displayed pixel still gets its own
  sample. Shadows, dialogue portraits, post-processing reductions and full-screen passes keep 1×1. Leia (full pair)
  and 2D: 1×1. The shading rate is dynamic state of every pipeline whenever the card offers it, 2D included, so the
  launcher's precompilation (run without `recomp.ini`) covers every mode with one set of pipelines.
  `RECOMP_STEREO_VRS=0`: full rate. Profiled frame (Pepper, interlaced): 19.2 → 15.6 ms of draws.
- **Quad lanes under coarse shading** (`glsl.py`, `QUAD_AIDES`). The translated fragment shaders emulate the console's
  quad swizzles (FSWZADD, SHFL.BFLY 1/2) with the lane `parity(x) | parity(y) << 1` of `gl_FragCoord`. At a 1×2 rate,
  `gl_FragCoord` is the centre of the two-pixel fragment, always odd, and the top lanes took the bottom lanes' sign
  (296 fragment shaders, including the expensive materials). The lane is now computed once at the top of `main()` from
  the position divided by its own fine derivative (the fragment size: exactly 1.0 at normal rate, so 2D lanes are
  unchanged). Shader step 56 s and pipeline precompile 34 s at the update on an RTX 3080.

Remaining stereo overhead outside draws: ≈ 1.9 ms per frame against ≈ 0.3 in 2D (render passes and barriers of the
right-eye replay).

## Stereo: convergence lag on close-ups (2026-11-17)

When the subject came much nearer within a shot (an Arwing entering a tutorial shot: target 351 → 64 units), the
convergence moved at most 3 % per frame and took 62 frames (1 s) to get within 25 % of the target; the Arwing stayed
far in front of the screen meanwhile. `RECOMP_STEREO_CONV_LOG` lines now also give the view rotation (`turn`, degrees),
camera move relative to the subject distance (`move`) and focal change (`focal`) since the previous frame.

- **Fast descent toward persistent near depth** (`stereo_mesurer`): the convergence moves 35 % of the gap per frame
  (at most 15 %) toward the farthest of the last 8 raw targets, when even that one is nearer than the convergence.
  Same tutorial shot: within 25 % after 14 frames (was 62), within 10 % after 16 (was 68). The 8-frame persistence
  keeps buildings that cross the centre of Corneria City for 2–3 frames from pumping the depth (oscillation windows
  comparable to before: worst back-and-forth 0.34 log against 0.28). Receding stays at 3 % per frame, so the
  left-eye measurement feedback can't oscillate. `RECOMP_STEREO_CONV_FAST=0`: 3 % both ways.
- **Cuts without word 434** (`stereo_saut_camera`): the view axis turning more than 25° in one frame, or the focal
  length (P00) changing more than 10 %, is a cut (snap and separation fade, as for word 434). Within shots: 0–3° per
  frame (hangar, Pepper, cockpit, Corneria flight, 9,282 frames). Not camera translation: in the cockpit the camera
  flies with the Arwing, 5 times the subject distance per frame. One cut found in the campaign holoviewer (27.5°).
  `RECOMP_STEREO_CUT_DETECT=0`: word 434 only.

## Stutter at scene cuts: texture staging memory (2026-11-18)

The worst hitches of a Corneria run (100 to 160 ms, at the cut into the cockpit cinematic and at the hand-over to the
level) were the same in every build, 2D included, and changed size from run to run. `RECOMP_GPU_TIMES` showed a normal
GPU time on those frames, `RECOMP_FRAME_TRACE=N-M` (now a range) no slow system call on the presenting game thread.
New opt-in timers located them:
- `RECOMP_SLOW_MS=n`: game NVN calls and GPU-thread items over n ms. The GPU thread spent 35 to 83 ms on one command
  list, while the game waited in `nvnWindowAcquireTexture` (up to 76 ms) for a free window texture.
- `RECOMP_SLOW_OP_MS=n`: operations, draws (per stage) and texture uploads (per step) over n ms, and waits and holds of
  the memory-saver lock (`g_rel_lock`, with the source line). Single draws took 5 to 34 ms, all in texture binding:
  first uploads of 2048×2048 textures (5.3 MB) took 4 to 16 ms in the block-linear deswizzle and hash, already spread
  over 8 threads: 0.3 to 1.3 GB/s.
- Cause: the staging buffers were in the first HOST_VISIBLE | HOST_COHERENT memory type, uncached write-combined on
  NVIDIA (type 3 on the RTX 3080; type 4 adds HOST_CACHED). The deswizzle writes 16-byte pieces on 8 rows at a time,
  which write-combining handles badly.
- Fix (`transit_prendre`): cached host memory when the card offers it; the GPU copy reads it over the bus as fast.
  `RECOMP_STAGING_WC=1`: as before. Same textures: deswizzle + hash 0.3 to 0.7 ms (5.3 MB), 4 ms for an 8192×4096
  (42.7 MB).

Corneria, frames 4,000 to 10,251, interlaced 1920×1080 (two runs before, three after; 2D one each):

| | worst frame | frames over 100 ms | over 50 ms |
|---|---|---|---|
| 3D, build of 2026-11-17 morning (3aeb42d) | 95 ms | 0 | 3 |
| 3D, before the fix | 114 to 136 ms | 1 to 2 | 1 to 4 |
| 3D, after | 62 to 82 ms | 0 | 1 to 2 |
| 2D, before (`RECOMP_STAGING_WC=1`) | 154 ms | 1 | 3 |
| 2D, after | 75 ms | 0 | 3 |

Intro scene loads: 142 and 132 ms against 331 and 164 ms. What remains at the cockpit cut (60 to 65 ms) is about 14
draws of 1 to 3 ms each that create and fill new images (image creation and memory allocation per image now dominate).
The zero-page sweeps (every 30 s) hold the memory lock in short pieces and add to a stall when they land on one.

## Dots on faded obstacles, black squares on explosions: not from the stereo shading (2026-11-18)

The checkerboard dots on towers, walls and billboards between the camera and the Arwing in Corneria are the game's
dithered fade of occluders (`main.shader_graph[depth_prepass_dithered_opacity]` and similar: a screen-position dither
with `discard`), which the temporal anti-aliasing does not always smooth when the camera moves fast. Scored on
snapshots of the same firing route (isolated bright dots per frame, worst frames): 3D half-rate shading 21.0 / 4.0 /
38.3, 3D full-rate 37.9 / 12.2 / 27.9, the build of 2026-11-17 morning 9.7 / 12.6, 2D 3.6 / 11.4. A first comparison
(one full-rate run, worst 1.2) wrongly blamed the half-rate shading: that run never flew past the wall. Exclusions
tried and dropped (`RECOMP_STEREO_VRS_SKIP=blend,prepass,nowrite,a2c,<name part>`, kept as a diagnostic): none changes
the scores beyond the run-to-run spread.

Black squares around the smoke of falling enemies (seen by the user in the opening sea section of Corneria): not
reproduced in 3 firing runs (half-rate, full-rate, 2026-11-17 morning build; fire is `Y`). Black artifacts on
explosions were already reported on 2026-11-12 and 13 in 2D (see "Black artifacts on explosions" above), before the
stereo work; still no capture of one.

Update (2026-11-18): the user reports the black squares fixed in the 1.1.2 build. The cause was never captured, so it is
not known which change removed them.

Update (2026-12-31): they were not fixed. Reported again; cause found, see "Black squares instead of explosions" below.

## Leia SR: views at the size the SDK recommends (2026-11-19)

A player with two SR monitors (Samsung Odyssey 3D on a laptop RTX 5070, Acer SpatialLabs on a laptop RTX 5080) reported
a low frame rate. On a 4K SR panel the Leia output rendered each eye at the screen's resolution (Auto: 2160p) and built
a pair of 2 × 3840 × 2160, while the weaver uses one view of half the panel in each direction. The SR SDK's
`directx12_weaving` example sizes its views with `SR::Display::getRecommendedViewsTextureWidth/Height` and makes the
pair twice that width; the SDK's default is half the physical resolution in each direction (1920 × 1080 on 4K panels,
reported by the DisplayXR Leia plug-in project; no official Leia page gives the number).

- **Bridge, interface version 2** (`leia_sr_abi.h`, `sar_leia_sr.cpp`): `view_size` returns the recommended size, read
  once the weaver exists on a short-lived SR context of its own (SR-lib keeps its context private); the log line gives
  the display's resolution, physical resolution and recommended view. `resize` takes the view size and the woven size
  separately. A version 1 DLL is refused (side by side, as for any version mismatch): rebuild the DLL with the game.
- **Renderer** (`leia_tailles`, `leia_taille_vue`): pair of 2 × view, woven image at window size. View size:
  `RECOMP_LEIA_VIEW` (`full`: the old pair; `LxH`), else the SDK's, else half the window (the SDK's default).
- **Auto resolution** (`display_mode`): capped at 1080p with the Leia output, so each eye is rendered at the view size
  instead of 2160p (a quarter of the pixels on a 4K panel). The SR panel is often not the main screen on a laptop, so
  the cap is a fixed 1080 rather than half of the main screen. An explicit Resolution setting still wins.
- **Simulated weave** (`SAR_LEIA_SIMULATE`): with a pair smaller than the window, the known copy goes unscaled into the
  top-left corner and the rest is cleared to black. `SAR_LEIA_SIMULATE_VIEW=LxH` sets the size the simulated SDK
  recommends.

Checked in simulation (RTX 3080, 1920 × 1080 window, frame 2400 of the tutorial): no recommended size gives a
1920 × 540 pair; `SAR_LEIA_SIMULATE_VIEW=1280x720` a 2560 × 720 pair. Woven image identical to the pair's copy, rest
black, each half the whole eye scaled down (correlation 0.998 with that eye's snapshot). Not checked: the real weave on
a panel, the SDK's actual value on one, the 1080p cap on a 4K screen (this PC has a 1080p screen), and the frame rate
gained.

## Validation pass for AMD and Intel (2026-11-21)

No AMD or Intel card to test on (the Ryzen 7950X's RDNA2 graphics is disabled in Device Manager, code 22, with AMD's
driver 32.0.21030 installed). NVIDIA's driver tolerates misuse of Vulkan that stricter drivers turn into corruption or
crashes, so the first step is the Khronos validation layer of the Vulkan SDK on the RTX 3080, which no longer drops
the game to 1-5 fps (60 fps in 2D, 13-14 fps in stereo with core checks, 2-9 fps with synchronization checks).

Settings (the game has no debug messenger: the layer writes its own file):

```
VK_ADD_LAYER_PATH='C:\VulkanSDK\1.4.363.0\Bin' VK_INSTANCE_LAYERS=VK_LAYER_KHRONOS_validation
VK_KHRONOS_VALIDATION_DEBUG_ACTION=VK_DBG_LAYER_ACTION_LOG_MSG VK_KHRONOS_VALIDATION_LOG_FILENAME=<file>
VK_KHRONOS_VALIDATION_REPORT_FLAGS=error,warn VK_KHRONOS_VALIDATION_DUPLICATE_MESSAGE_LIMIT=200
VK_KHRONOS_VALIDATION_VALIDATE_SYNC=true   (synchronization checks)
```

Runs (fresh save, intro and tutorial, 150 to 200 s; Corneria 300 s): core checks in 2D, SBS, interlaced and Leia SR
simulated; synchronization checks in 2D, SBS and Corneria interlaced.

- **Fixed: convergence depth sample** (`stereo_echantillonner`, stereo only). The 384 depth texels are copied out in
  the middle of the frame, and the pass that resumes writes that depth (storeOp STORE) with no dependency on the
  copy's read (`SYNC-HAZARD-WRITE-AFTER-READ`, 199 in 180 s of SBS). A driver that overlaps the copy with the pass
  could sample a depth being overwritten: a wrong convergence, not a damaged image. Barrier after the copy: copy /
  transfer read → early and late fragment tests / depth read and write.
- **Fixed: memory model of the tensor-core shaders.** The `.cm.spv` variants (GL_KHR_memory_scope_semantics, atomics
  of QueueFamily scope) declare the Vulkan memory model, never enabled on the device (`pCode-08740`,
  `vulkanMemoryModel-06266`, 26 modules). `vulkanMemoryModel` (and the device scope when offered) is now enabled with
  the tensor cores, which also require it; without it, the emulated variant. In practice only NVIDIA takes this path
  (M16 N8 K16 in half floats).
- **False positive: interlaced packing** (`SYNC-HAZARD-WRITE-AFTER-WRITE` on `vkCmdCopyImageToBuffer`). The two eyes
  are copied into alternating rows of one buffer (offset one row, row pitch two rows): the bytes never overlap, but
  the layer compares whole address ranges. Left as is; it fills the message limit of its kind in interlaced runs.
- **Still open: `Input-08733`** (limitation 23): integer vertex attributes (`R8G8B8A8_UINT`) read as float `vec4` by the
  translated vertex shaders. Undefined behaviour that NVIDIA happens to handle; the most likely thing left to differ
  on AMD and Intel. Fix in the translation: type the input from the attribute format at pipeline time.

After both fixes: 2D and SBS under synchronization checks give only `Input-08733`; the tensor cores are still used.
Corneria in SBS under synchronization checks (2026-11-23, 300 s, A pressed every 4 s for the whole run: with A only
up to 120 s the game is fast enough under validation to stay on the mission screen): open sea with the water
reflections (mirrored camera rendered per eye 6 times), the cliff passage, a crash and restart; only `Input-08733`, no
hazard. So no write-after-write was hidden behind the interlaced false positive.
Not done: GPU-assisted validation, the profiles layer with AMD and Intel device profiles, and a run on the AMD driver
through the iGPU.

## Integer vertex inputs (2026-11-23)

Limitation 23, the last validation error (`VUID-VkGraphicsPipelineCreateInfo-Input-08733`): glsl.py declares every
vertex input as a float `vec4` and only reads its bits (`floatBitsToUint(vinK[c])`), like the console's attribute
load, but the game binds `R8G8B8A8_UINT` at locations 2 and 5 (bone indices, judging by the characters' shaders).
Vulkan requires an integer input for an integer format; what a float input receives is undefined. NVIDIA passes the
bits unchanged, another driver may convert the integer to a float (index 3 becoming the bits of 3.0f), which would
break skinning.

- **Fix at pipeline time** (`vs_entrees_entieres`, `spirv_entrees_entieres`, `format_entier`): when the vertex formats
  of a pipeline give a location an integer format, the vertex shader is used in a variant where that input is a
  `uvec4` (UINT) or `ivec4` (SINT). The SPIR-V rewrite adds the missing integer and Input pointer types, moves the
  variable after them with its new type, retypes its access chains, and follows each load with an `OpBitcast` to the
  original float type: the bits read are the same and the rest of the module is untouched. Variants are cached by
  shader and masks, keep the original's name and metadata (stereo detection by shader name unchanged) and have their
  own module, library and pipelines (the pipeline key already holds the formats). Any other use of the input, or an
  input that isn't a float `vec4`: the original module, logged. `RECOMP_VTX_INT_PATCH=0`: never (as before);
  `RECOMP_VTX_INT_DUMP=<dir>`: writes each rewritten module.
- **Offline check** (rewrite code compiled alone, scratchpad): all 900 vertex shaders of the cache that read location 2
  or 5, rewritten as UINT and as SINT at both: 1,800 modules, none refused, all accepted by `spirv-val --target-env
  vulkan1.3 --uniform-buffer-standard-layout --scalar-block-layout` (the 900 originals too; without the layout flags
  the originals already fail on the uniform array stride).
- **In game** (RTX 3080, 2D intro, 110 s): 5 variants (one UINT at location 2, four at location 5), no validation
  message left with core checks. The variants are compiled at first use (the startup preparation knows no vertex
  formats): 1 to 3 ms each with module creation, 2.1 ms of pipeline creation in the draws that first used them
  (`RECOMP_SLOW_OP_MS=5`, frames 1634-1635); later sessions take them from the pipeline cache. General Pepper's
  close-up, drawn after them, looks the same as with the previous build. The two runs' timelines drift (startup
  preparation 45 s in one run, cached in the other), so snapshots at the same frame number show different moments:
  no pixel-exact comparison was possible.
- Not checked: a driver that actually converts (the AMD iGPU would show it), levels after Corneria (other integer
  formats are handled the same way).

## Shader survey: a second launch when the first finds nothing (2026-11-23)

Clean install of the 1.1.2 package (2026-11-23): the build's shader survey (`preparer.releve_shaders`, the hidden game
up to its 600th frame) reported "0 created by the game at startup in 14 s", and the first real launch then dumped 131
unknown shaders at 4 s (the startup shaders that are in no romfs shader package: DLSS networks and related passes,
never drawn in normal play; 0 missing shaders in the runs). Launched again exactly as the survey does (same variables,
folder and arguments, fresh save, `recomp.ini` removed as on a first launch), the game created all 131 at 4 s every time
(4 launches). The loading messages of the survey launch are identical up to the title screen; it just never created
these programs, nor made the 112 MB `MapPhysicalMemory` that comes right before them. Cause not found (nothing outside
logs is written between launches). The package of 2026-11-19 most likely got them (its first launch dumped nothing).

- **Fix** (`releve_shaders`, `lancer_releve`): when the first launch reaches frame 600 without an unknown shader, a
  second launch (`releve_shaders_2.log`). On the test install: with the 131 unknown, one launch finds them and they
  are translated (shader cache 2,309 → 2,446 SPIR-V files, step 18 s); everything known, two launches, 0 found, 29 s
  (+14 s on rebuilds). Not shown: a second launch catching what a first one missed (the miss could not be reproduced).
- **Clean-install test recipe**: `env -i` with `RECOMP_SANS_MSYS2=1` (otherwise the preparer adds
  `C:\msys64\ucrt64\bin` to PATH); inside `env -i`, `timeout` by its full path, or Windows' own `timeout.exe` runs.

## Black squares instead of explosions: the channel order of a recycled texture (2026-12-31)

**The defect** (reported since 2026-11-12, in 2D and 3D): some enemies, and the player's Arwing when destroyed, leave
black squares where the explosion, smoke and sparks should be. At random.

**Cause.** The game streams its effect textures: 128 × 128 first, 2,048 × 2,048 two to five frames later, always in the same
few memory places. When a new texture object lands on an address already seen, with the same size and format,
`get_image_base` reuses the Vulkan image (and uploads the new pixels if they changed). But the channel order
(`nvnTextureBuilderSetSwizzle`) stayed that of the first object: `im.swz` was only updated when the pixels changed, and
the cached views kept the old one even then. Formats 77 and 78 (BC7) come in two orders: 2341 (alpha forced to 1; 448 of
the 737 objects of format 78 in a 100 s run) and 2345 (real alpha, 289). A smoke sheet that inherits 2341 is opaque, and
its black background shows as a square.

- **Shown by forcing it**: alpha 1 on formats 68 and 78 gives exactly the reported picture (stacked black squares over the
  dying enemy).
- **Happens by itself**: 4 collisions in a 5-minute flight, one of them a 2,048 × 2,048 of format 78 that wanted 2345 on
  an image made with 2341. A natural black square itself was never captured, so the link to the reports is
  strong but not proven.
- **Fix**: `bind_tex_id` passes the order of the object being read, `sample_view` keeps one view per order. Each
  collision is logged ("on an image made with"). `RECOMP_TEX_SWIZZLE=0`: old behaviour.

**Second fault found on the way: textures drawn after their object is destroyed.** The game finalizes texture objects and
goes on drawing with their descriptors (on the console the GPU just reads the memory). If the image had been evicted
(`evict_unreferenced`: no object, unread for 5 s) or never made, `get_image` returned nothing, silently, and the draw read
whatever that slot of the texture set still held. 12 cases in the same 5-minute flight. Destroyed objects are now
remembered (`g_tex_mort`) and the image is made again from memory, without a reference, so it goes back to the capped
cache. `RECOMP_DEAD_TEX=0`: old behaviour (counted in the log).

Not explained: a small orange square with a "4" in it next to an enemy for two snapshots, once, in a run with
`RECOMP_UNREF_CAP_MO=1` and the old behaviour. Not seen in the runs after it.

Tools: `RECOMP_FX_LOG=a-b` (textures of every effect draw), `RECOMP_FX_DUMP=1` (writes them to `tex_dump/`: game data,
delete it afterwards), `RECOMP_TEX_LOG=1` (order of every texture object); key script names `LSUP`, `LSDOWN`, `LSLEFT`,
`LSRIGHT` (left stick).

## Stereo: convergence locked to the player's Arwing, cuts without a fade (2026-12-31)

**The defect.** The Arwing doubled when it flew to the top of the screen in Corneria, and the convergence was slow enough
to strain the eyes. Measured on the same route: the Arwing stays 448 to 521 units from the camera in every frame of
flight, but the convergence went to 1,655 with the ship at the top (the depth grid only covers the centre), and sat at
about 25 for hundreds of frames whenever water spray crossed the centre 20 units from the camera. Coming back took 1 to
2 s. A longer play session's log swings from 25 to 3,050 the same way.

**The fix**: follow the player's own depth, read by the CPU every frame.
- `stereo_sujet`: `reperes_noter` already projects every Arwing of the main view. In flight (crosshair drawn since the
  last cut), the nearest one is taken, then the same one from frame to frame by its position in the camera's space, so
  a wingman flying past does not take over. The screen plane goes through distance × 0.852 × pop-out, which is where
  centred flight already was (495 units). When the ship is no longer drawn, the convergence holds for 90 frames.
- Cutscenes: an Arwing at the centre and nearer than what the grid measures is followed the same way (this rule was wrong as
  first written: see "Cutscenes almost instant" below, which also replaces the speeds given here).
- Moves: 35 % of the gap per frame, at most 15 %, then locked. The grid, used when there is no ship, now goes out as fast as
  it comes in; each reversal within 1.5 s lengthens its wait (8, 20, 50, 120 samples) so that it cannot oscillate.
- Cuts: flat only until the new shot is measured, then full 3D at once (it was a 15-frame ramp).
  `RECOMP_STEREO_CUT_FADE=n` brings a ramp back; `RECOMP_STEREO_SUBJECT=0`: grid only.

**Measured** in a 5-minute flight with two deaths (10,705 frames of flight): the ship's parallax stays between -0.32 and
-0.43 (percent of the half-width per eye, strength 5 %, pop-out 1.25), median -0.32. Eight cuts: full 3D after 2 to 4
frames. Tested in Corneria only: other stages, and all-range mode, use the same code but were not run.

### Cutscenes almost instant (2026-12-31, later)

With flight fixed, cutscenes were still slow, in rooms, portraits and cockpits too. Measured on Corneria's opening cutscene, unskipped (`.local/cine.sh`), and on a new game's opening (Pepper's room, the
cockpits, the training).

- **A fight between the two sources**, brought in by the change above: 200 frames of one shot (a wing at 30 units, another
  Arwing at 1,455). The ship rule compared itself with the opaque grid's 30th percentile only (the clouds), took the far
  Arwing and pushed the screen out; the left eye's camera, which moves with the convergence, went into the wing; the
  measurement pulled the screen back, and so on. In another shot the first frame was right (364) and the rule then
  dragged it to 1,917. Now a ship can only bring the screen nearer than everything measured, transparent parts included.
- **Delays**: a median of 5 samples, 8 samples of waiting, 15 % per frame at most (a factor 10 took 15 frames or more).
  Without a crosshair (cutscenes, rooms, cockpits, portraits) it is now 3 samples, then half of the gap per frame, no cap: a
  factor 10 in about 6 frames. In flight with no ship to follow, still 8 samples (Corneria City's buildings).
- **A tracked ship** has no lag at all: the convergence is its distance times a factor that starts at the jump and halves
  each frame (before, 35 % of the gap per frame: 8 % late on a camera closing in at 3 % per frame).
- **The first 12 frames of a shot**: any correction is made in one frame.

Frames in 3D more than 10 % away from their target (`.local/retard.py`), same shots:

| Scene | before (the change above) | after |
|---|---|---|
| Corneria's opening cutscene, from the first cloud shot to Slippy | 12.2 % of 2,049 | 0.6 % of 1,971 |
| New game's opening, Pepper to the training | not measured | 0.3 % of 8,013 and 0.7 % of 3,317 (two runs) |

Every cut in both scenes takes its final value on its first 3D frame, except one shot of the squadron that moves by
itself. Flight unchanged (parallax -0.33 to -0.32, 59.4 fps mean).

## Stereo: bands at the left and right edges (2026-12-31)

**Cause.** The HUD depth moves the whole interface by half its value in each eye: 19 pixels at 1080p with -2 %. Whatever the
game lays up to the edge of the screen then stopped 19 pixels short of it, on the left in one eye and on the right in the
other. The 3D scene itself was complete up to the edges.

**Fix** (`draw_verrouille`): an interface draw that touches both sides (letterbox bars, veils, fades:
`vui_pleine_largeur`) is no longer moved. For the others, the uncovered strip is filled by the same draw, stretched from
the columns next to the edge. The panels' own bright border (about 17 pixels along the screen edge) is left out: stretched,
it made a green band. Checked in the menus, the letterboxed scenes and in flight, both eyes. `RECOMP_HUD_LOG=n1,n2`
lists the interface draws of a frame with their boxes.

Speed with all of this, interlaced at 1080p: 59.1 fps mean over 2,353 frames of flight, 48 frames over 25 ms (2.0 %). One
run, not a comparison with the previous build.
