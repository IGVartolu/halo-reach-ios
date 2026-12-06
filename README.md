# Halo Reach iOS: a native port for iPhone and iPad, built on static recompilation

An unofficial, personal project: Halo Reach (Xbox 360) running natively on iPadOS and iOS on Apple silicon. It isn't emulated. The game's PowerPC code was statically recompiled to ARM64 ahead of time, and its Xbox 360 graphics run through Vulkan on Metal.

> **Not affiliated with, endorsed by or connected to Microsoft, Xbox Game Studios, Bungie or 343 Industries.** "Halo" and "Halo Reach" are trademarks of their owners. This page only describes the technical work. It does **not** distribute the game, its files, any recompiled game code or an app build. To run anything like this you need your own legally owned copy of the game.

## Latest: 1.1.0 (6 December 2026)

Tested on the iPad before release:

- **Stays in landscape during play.** Turning the iPad upright no longer switches the game to portrait or leaves a stretched picture.
- **Multitasking on the first swipe.** Home, the app switcher, Control Center and notifications answer one swipe again; before, it took several.
- **Settings menu as in the Halo 3 port.** A gear at the top right opens a menu with Edit controls, Look speed, Button size, Button style (Clear or Xbox colours), Aim while firing, Invert look, Touch controls, Performance HUD and Reset control layout.
- **Cleaner launcher.** Options that did nothing on iOS are gone: VSync (iOS offers one present mode only), the resolution choice (only 720p boots) and "Pause in the background" (the game always pauses there).

## What it does today

- Boots the retail game and plays the campaign on an iPad (tested on an A20 Pro iPad). The same app runs on iPhone, with its own controller layout (not tested on an iPhone yet).
- Launcher with presets (look, balance, battery), 30 or 60 fps, MetalFX upscaling, and a water switch.
- Touch controller: a floating left stick that follows your finger, look by dragging, an editable button layout, look speed up to 4×, and haptics. Game controllers (Xbox, PlayStation, MFi) work too.
- In-game settings menu (the gear, top right, as in the Halo 3 port) and a performance overlay: fps, frame time graph, GPU time per frame, CPU time per thread, memory and heat.
- The launcher turns with the device; the game plays in landscape.

At the 60 fps setting the test iPad reaches about 30 to 45 fps. At the 30 fps setting it holds a steady 30:

### Measured: one 19-minute session (6 December 2026)

| | |
|---|---|
| Device | iPad with A20 Pro, 12 GB |
| Settings | 30 fps, 720p, MetalFX upscaling to the screen |
| Played | 19 min 27 s in one sitting (Winter Contingency, then ONI: Sword Base), no crash |
| Frame rate | 29.5 fps average, median 30; 87% of the time at 28.5 fps or more |
| Hitches | First-time shader compiles: the Sword Base opening cutscene, two new areas, and one 1.85 s stall |
| Heat | "Nominal" for 13 min 45 s, then "fair"; frame rate unchanged after it warmed |
| Load | GPU about 90% busy at 30 fps (the main source of heat); CPU 1 to 2.7 cores |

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
- **Settings menu stuck in the game window:** replaced the system menu with an own menu, laid out like the Halo 3 port's.
- **Rotation during play:** the game's own screen allowed every orientation and overrode the landscape lock. Now every window is held in landscape from the moment you press Play.

See [CHANGELOG.md](CHANGELOG.md) for build-by-build notes.

## Known issues

- **Frame rate:** about 30 to 45 fps at the 60 fps setting. The GPU and the game's two main threads (game logic and rendering) are near their limit.
- **Short hitches:** a few stutters of 100 to 225 ms during play. Their cause isn't known yet; they don't come from shader compiles.
- **Late pop-in:** the first time something new is drawn, it can appear about a second late while its pipeline compiles in the background. Each pipeline is saved, so it happens only once.
- **Only 720p:** 1440p and 4K stayed on a black screen, so the launcher no longer offers them.
- **iPhone:** supported by the app but not tested on an iPhone yet. Phones with less memory may close the game.
- **Leaving the game closes the app:** the runtime can't shut down and start the game again in the same process.
- **No online play:** Xbox Live features aren't available.
- **Startup log errors:** a few memory allocation errors appear while loading. The game runs normally after them.

## Status

Work in progress, for personal use. No builds, game files or recompiled code are published, and none will be provided on request.
