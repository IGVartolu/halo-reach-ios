# Halo Reach on iPad: a native port, built on static recompilation

An unofficial, personal project: Halo Reach (Xbox 360) running natively on iPadOS and iOS on Apple silicon. It isn't emulated. The game's PowerPC code was statically recompiled to ARM64 ahead of time, and its Xbox 360 graphics run through Vulkan on Metal.

> **Not affiliated with, endorsed by or connected to Microsoft, Xbox Game Studios, Bungie or 343 Industries.** "Halo" and "Halo Reach" are trademarks of their owners. This page only describes the technical work. It does **not** distribute the game, its files, any recompiled game code or an app build. To run anything like this you need your own legally owned copy of the game.

## What it does today

- Boots the retail game and plays the campaign on an iPad (tested on an A20 Pro iPad).
- Launcher with presets (look, balance, battery), resolution, 30 or 60 fps, MetalFX upscaling, and a water switch.
- Touch controller: a floating left stick, look by dragging, an editable button layout, look speed up to 4×, and haptics. Game controllers (Xbox, PlayStation, MFi) work too.
- In-game settings panel (the gear) and a performance overlay: fps, frame time graph, GPU time per frame, CPU time per thread, memory and heat.
- Portrait and landscape.

Measured on the test iPad at 720p with MetalFX and the 60 fps setting: about 30 to 45 fps, and the iPad stays cool. Higher resolutions aren't practical yet.

## How it works

1. **Static recompilation.** The game executable is translated function by function from PowerPC to C++ ahead of time (the ReXGlue approach, based on the work of the Xenia and XenonRecomp communities). It's then compiled for ARM64 like any other iOS app. Nothing is interpreted or translated just-in-time at runtime, which is what makes it possible on iOS.
2. **Runtime.** A runtime library provides what the console's kernel, memory model, threads, file system and audio did, on top of iOS.
3. **Graphics.** The Xbox 360 GPU (Xenos) command stream is translated into Vulkan, with its shaders converted to SPIR-V. MoltenVK then runs that on Metal.
4. **iOS layer.** A UIKit launcher, a touch controller, controller input, the window and lifecycle handling (pause in the background), and MetalFX spatial upscaling, synchronised with the Vulkan frame on the GPU through Metal shared events.

## Problems solved along the way

- **Blocky squares when upscaling:** MetalFX read frames before Vulkan had finished them. Fixed by ordering both on the GPU with timeline semaphores exported as Metal shared events, and two alternating output images.
- **Missing or flickering water:** Reach draws its water with tessellated triangle patches, which were switched off by default. They're now drawn, with a switch in case a device can't handle them.
- **One-second freezes in new areas:** the frame waited for MoltenVK to compile new pipelines, some taking 1 to 2.5 seconds. Draws that need an unfinished pipeline are now skipped for that moment, so the game keeps running.
- **Log spam:** a warning written hundreds of times a second now appears once.
- **Settings menu stuck in the game window:** replaced the system menu with an own panel.

See [CHANGELOG.md](CHANGELOG.md) for build-by-build notes.

## Known issues

- **Frame rate:** about 30 to 45 fps at the 60 fps setting. The GPU and the game's two main threads (game logic and rendering) are near their limit.
- **Short hitches:** a few stutters of 100 to 225 ms during play. Their cause isn't known yet; they don't come from shader compiles.
- **Late pop-in:** the first time something new is drawn, it can appear about a second late while its pipeline compiles in the background. Each pipeline is saved, so it happens only once.
- **Higher resolutions:** above 720p, the first start compiles every shader again (minutes on a black screen), and the game then runs far slower. 720p is the minimum the engine renders.
- **Rotation:** turning from portrait to landscape during play could leave the picture the wrong size and the buttons unresponsive. A fix is in 1.0.0 but hasn't been confirmed on a device yet.
- **New in 1.0.0, not yet tested on a device:** the floating left stick and the rotation fix.
- **Leaving the game closes the app:** the runtime can't shut down and start the game again in the same process.
- **No online play:** Xbox Live features aren't available.
- **Startup log errors:** a few memory allocation errors appear while loading. The game runs normally after them.

## Status

Work in progress, for personal use. No builds, game files or recompiled code are published, and none will be provided on request.
