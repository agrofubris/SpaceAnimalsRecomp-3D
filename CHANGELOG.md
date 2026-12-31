# Changelog

## 1.1.2 (3D edition) — black squares, instant convergence, water reflections, smoother 3D

- Fix, in 2D and 3D: black squares where some explosions, smoke and sparks should be, when an enemy or your Arwing is
  destroyed. A new texture loaded in the place of an older one could keep the older one's channel order, with the
  transparency forced off. Textures drawn after the game discards them are now also made again when needed.
- Automatic convergence, in flight: it is now locked to your Arwing, wherever it is on the screen. The Arwing used to
  double when it flew to the top of the screen, and water spray close to the camera could move the whole depth. In a
  5-minute flight in Corneria, the Arwing's depth stayed practically constant.
- Automatic convergence, in cutscenes (ships, rooms, cockpits, portraits): almost instant. After a cut, the picture is
  flat for 2 to 4 frames, then in full 3D at the right distance, without a fade. Within a shot, a change is followed in
  about 0.15 s. In Corneria's opening cutscene, 0.6 % of the frames are more than 10 % away from their target.
- Stereo fix: no more vertical bands at the left and right edges of the screen. They came from the HUD depth, which moved
  the black bars, the menus' panels and the HUD's corners away from one edge in each eye.
- Stereo fix: the water reflections in Corneria now have their own depth in each eye. They used to be drawn once for
  both eyes, so near the horizon they floated in front of the ocean. The reflection camera now gets its own per-eye
  offset, like the main camera, and its pass is drawn for each eye.
- Stereo fix: the markers over your wingmen (the arrow and name over Slippy, Peppy and Falco) now sit at their
  wingman's depth, instead of floating at the HUD's depth in front of them.
- Faster 3D in busy scenes: entering Corneria City no longer drops to about 35 fps in 3D (about 52 at the lowest
  point now, 60 elsewhere, on an RTX 3080).
- Faster 3D in conversations: 57 to 60 fps instead of 42 to 50 (RTX 3080, 1080p). The interlaced output is put
  together in a few copies instead of one per screen line, and each eye is shaded at the resolution the output
  actually shows (every other line for interlaced and top and bottom, every other column for side by side and
  cross-view); depth and edges stay sharp.
- Scene cuts that the game doesn't mark are now recognized by the automatic convergence too.
- Smoother scene changes, in 2D and 3D: the hitches of 100 to 150 ms when a cutscene cuts or a level starts are gone
  (about 60 to 80 ms at the worst moment now, on an RTX 3080). New textures were prepared in a kind of memory that is
  slow for the way they are rearranged; they now use cached memory and are ready about ten times faster.
- Leia SR displays (Samsung Odyssey 3D, Acer SpatialLabs and others) need far less graphics work: each eye is now
  rendered and woven at the view size the SR software asks for (1920 × 1080 on 4K panels) instead of the panel's full
  4K, a quarter of the pixels. With Resolution on Auto, the Leia SR output renders at 1080p. Not yet tested on a
  real SR panel: reports are welcome.
- Groundwork for AMD and Intel graphics cards: the renderer now passes Vulkan's validation checks, including the
  synchronization checks, in 2D, in 3D and in Corneria. Three issues that NVIDIA's driver tolerates but others may
  not were fixed: a missing wait after the 3D convergence reads the depth, a Vulkan feature the tensor-core shaders
  use without it being switched on, and integer vertex data (the bone indices of characters) read by the shaders as
  floating-point numbers. Not yet tested on an AMD or Intel card: reports are welcome.
- Building the game: the step that starts the game briefly to find the shaders it creates at startup now tries a
  second time when the first try finds none. Once, on a new install, it missed 131 of them (shaders not drawn in
  normal play); a rebuild takes about 14 s longer.

## 1.1.1 (3D edition) — stereoscopic 3D, Leia SR, all shaders

First release of SpaceAnimalsRecomp 3D, based on SpaceAnimalsRecomp 1.1.0 by SerenityG4K.

- **Native stereoscopic 3D** (launcher: **3D** page): each eye is rendered by its own camera. Outputs: interlaced
  (passive displays), side by side, top and bottom, cross-view, and **Leia SR** eye-tracked displays (needs Leia's SR
  Platform, otherwise side by side). Settings: swap eyes, depth strength, convergence (automatic or fixed), pop-out,
  interface depth.
- With 3D on, DLSS and FSR are off; each eye keeps the game's own anti-aliasing.
- **All 2,468 shader stages translate** (1.1.0: 2,388), including the console's tensor-core networks. They run
  bit-exact on the PC's tensor cores (`VK_KHR_cooperative_matrix`) where available, and are emulated otherwise.
- The console's own **NDSR** upscaler as an experimental switch (`RECOMP_CONSOLE_UPSCALE=ndsr`), at 60 fps on tensor
  cores.
- Stereo fixes: no more black triangles in Corneria (the convergence now updates once per frame), and text no longer
  garbled when the interface depth isn't zero.
- Automatic convergence:
  - no depth jump when a scene loads or a cutscene cuts: depth fades in once the new shot is measured;
  - steadier within a shot (median filtering, limited speed);
  - transparent objects such as holograms and glass are now measured too. The hologram globe in the intro hangar
    looks the same in both eyes instead of doubling.
- Updates now come from this edition's own releases, never from the original's, which would remove the 3D.

## 1.1.0 — FSR and DLSS, PlayStation and Switch controllers, better performance

Thanks again to everyone who opened an issue: most of this comes from your reports.

- **AMD FSR (experimental)**: upscaling for all graphics cards. FSR 3.1 on most cards, FSR 4 on some Radeon cards
  (we couldn't try FSR 4 ourselves: tell us how it goes).
- **NVIDIA DLSS (experimental)**, RTX cards only: DLAA or upscaling, with the DLSS 4 or DLSS 4.5 model.
- **PlayStation, Switch Pro and Joy-Con controllers** should now work, USB or Bluetooth (#3, #16).
- **Controller remapping** (#8): **CONTROLS › CONTROLLER** in the launcher. Click a button, then press the new one or
  click it on the drawing.
- **Improved performance** in busy scenes, and shorter hitches when the scene changes or a lot happens on screen
  (#10, #25: tell us if combat feels smoother).
- **Graphics card choice** in **GRAPHICS** (Auto takes the dedicated card with the most video memory).
- **3D rendering** at 100, 85, 75 or 67 % (experimental). It replaces the "Like the console" setting, which gave a
  black or grey 3D scene (#5).
- **Game location and desktop shortcut** (#14) in **SETTINGS**: **Move…** moves the whole install to another folder,
  without rebuilding the game.

Also in this version:

- Fixed: blue patches on the ground in Corneria city. Ground markings, cracks and explosion marks now look like on
  the console.
- Fixed: **UNINSTALL** left the install folder behind.
- #17, #19: should fix a rare crash, seen against Andross and at the end of the tutorial.
- #24: the build now keeps an eye on memory while it runs, instead of guessing at the start. It could fill all the
  memory on PCs with many CPU threads (seen on Linux with Proton).
- #18: the game no longer picks Microsoft's "Vulkan on Direct3D 12" layer instead of your real graphics driver. This
  should also help laptops with two graphics chips that showed a black screen (#23).
- #10: sharper picture on scaled screens (125 %, 150 %…).
- #5: the bug report no longer contains the path or the file name of your copy of the game, and the game's log no
  longer shows your Windows user name.
- If you see a new picture defect, `fast_rendering = false` in `recomp\build\full\recomp.ini` turns this version's
  rendering optimizations off. Please open an issue too.
- Updating from 1.0.3: say yes to the update, then **REBUILD NOW ›**. Only the last build steps run again (about
  2 minutes: the game itself isn't recompiled). Without rebuilding, only the launcher changes are active. The update
  also downloads the controller, FSR and DLSS libraries (about 96 MB) from their official sources.

This software uses NVIDIA DLSS. The DLSS library stays under NVIDIA's license, not the GPL (see the README).

## 1.0.3 — less RAM, better AMD support, faster build

Thanks to everyone who opened an issue: most of this comes from your reports.

- **Improved RAM usage**: the game uses much less memory.
- **Improved AMD card support.**
- **Faster build**: the game is now compiled with Clang, included in the package.

**About performance**: on Switch 2, the game needs DLSS to run smoothly: it draws at a lower resolution and DLSS
upscales the picture. SpaceAnimalsRecomp has no DLSS yet and draws everything at native resolution. The picture is
sharper, but it needs a lot more power from your graphics card. DLSS on PC is on the roadmap.

Also in this version:

- Fixed #1: the build no longer stops when the GPU driver crashes on a shader, or when the folder path has square
  brackets.
- Fixed #4: you can move or rename the install folder without rebuilding.
- Fixed #12: the launcher window no longer stays black on screens at 270 Hz or more.
- #13: the game should no longer stop by itself after a long black screen at start (seen on an AMD card).
- Should fix pieces of the Arwing drawn on Slippy's face in a cutscene.
- #9: might fix **Single Player** not responding in the campaign menu after the tutorial. Please tell us if you still see it.
- **BUG REPORT** button in the launcher: it makes one zip with your hardware and the logs, ready to attach to an issue.
- The launcher asks before installing an update.
- Nothing opens by itself during the build anymore, and the launcher window is bigger.
- You can change the keyboard keys on the launcher's **CONTROLS** page, with two layouts ready: WASD (QWERTY) and ZQSD
  (AZERTY). Controllers still follow the button position.
- **UNINSTALL** button, or `uninstall.bat`. It never touches your copy of the game.
- Saves are now in `%APPDATA%\SpaceAnimalsRecomp\save`. Your old saves are copied there the first time you play
  after rebuilding.
- Updating from 1.0.2: say yes to the update. The launcher then asks if you want to rebuild the game, or you can
  click **REBUILD NOW ›** later. Some improvements require rebuilding the game: without it, only the launcher changes
  are active, and the RAM, AMD, save and keyboard key changes are not. Your copy, your saves and your settings stay.

## 1.0.2 — launcher background included, shorter build

- **Launcher background included**: the clips that play behind the launcher (gameplay recorded by SerenityG4K) now
  come with the package. The build no longer runs the game for several minutes to record them; the launcher shows them
  from the first start. **SETTINGS › RE-RECORD FOOTAGE** still records new ones from your own copy.
- **Shaders created by the game**: the build now runs the game for a few seconds, muted, to collect the 80 shaders the
  game creates when it starts (they are not in the shader archive of the copy), then translates and precompiles them
  with the others: 2,388 shaders. Up to 1.0.1, the clip recording did this along the way.
- **Correction of the 1.0.1 notes**: they said that a new install lacked these 80 shaders. In fact the clip recording
  collected them; only a build where the recording was skipped or failed lacked them.
- **Updating from 1.0.1** with the launcher: the update is 60 MB, because of the clips. Nothing is rebuilt.

## 1.0.1 — lighter package, third-party licenses

- **Licenses of the bundled tools**: the package now has `THIRD_PARTY_NOTICES.txt`, which lists every bundled component
  with its exact version, its license and where to get its source code, and a `LICENCES` folder with the full license
  texts (GPL 3, LGPL 3 and 2.1, GCC Runtime Library Exception, MinGW-w64, isl, zlib, zstd, glslang). Both are also in
  the source repository, in `recomp/licences/`.
- **Lighter package**: GCC and glslang are reduced to the files the build uses (list made by tracing the real build
  commands). The download is 91 MB instead of 316 MB, and 424 MB once extracted instead of 1.1 GB. When the install
  path has spaces, the compiler copy in `C:\ProgramData\StarFoxRecomp` is about 400 MB instead of 1 GB. Removed:
  Fortran, Objective-C, LTO, gdb and its Python, CMake, Doxygen, Cppcheck, ctags, premake, NASM, Yasm, ccache, gcov and
  the documentation.
- **Launcher**: in the source tree, `lanceur.exe` is now built at the root, next to `recomp`, as in the package.
- **README**: the project is experimental. It is at the "it runs" stage, not optimized yet, and has only been tested on
  an AMD Ryzen 7 9700X with an NVIDIA GeForce RTX 5070 Ti. Handheld PCs (Steam Deck, Lenovo Legion Go, ASUS ROG Ally…)
  are not tested yet.
- **Updating from 1.0.0** with the launcher: no code of the game changed, so nothing is rebuilt and **UPDATE GAME** takes
  a few seconds. An install updated from 1.0.0 keeps its full compiler, which still works. To get the lighter one,
  extract the 1.0.1 package to a new folder.
- **Known issue** (also in 1.0.0): on a new install, the build extracts 2,308 of the game's shaders from your copy;
  80 more (72 compute shaders) that the game loads at start are not extracted yet. A scene that uses one would miss
  that effect. A fix is planned for the next version.

## 1.0.0 — first public release

StarFox Remake [recompiled]: Star Fox (Nintendo Switch 2, update 2.0.0) as a native Windows program, built on your PC
from your own copy.

- **Recompiler**: the whole game code (main, sdk, subsdk0 to subsdk3) translated from ARM64 to C++, then compiled to x86-64.
- **Runtime**: Horizon OS kernel and services emulated at the system-call and IPC level; the NVN graphics API runs on
  Vulkan 1.3; the game's shaders translated to SPIR-V (2,388 stages).
- **Shader precompilation**: every shader compiled for your GPU on the first launch with Vulkan graphics pipeline
  libraries, plus a pipeline cache on disk: no shader compilation stutter in game.
- **Launcher** (`lanceur.exe`): builds the game from your `.nup` copy (SHA-256 check, extraction, recompilation, link,
  shaders), with progress and logs; full screen or windowed; game language (15), resolution up to 4K, frame rate,
  3D rendering, volume; background clips recorded from your copy's cutscenes; French and English.
- **Updates**: the launcher checks this repository's releases, downloads and verifies an update (SHA-256), installs it,
  and rebuilds only the parts whose code changed.
- **Game icon** taken from your copy at build time (never distributed).
- The whole game can be finished: it has been played through completely several times at 60 fps with sound, and it is
  rather stable.
- Known limits: 80 of the 2,468 shader stages are left to translate; 90 and 120 fps are not stable yet.
- Planned: NVIDIA DLSS, frame generation, mod support, online play, mouse controls, key remapping and several controllers, Linux.
