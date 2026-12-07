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
- Launcher with presets (look, balance, battery), 30 or 60 fps (40 in the next build), MetalFX upscaling, and a water switch.
- Touch controller: a floating left stick that follows your finger, look by dragging, an editable button layout, look speed up to 4×, and haptics. Game controllers (Xbox, PlayStation, MFi) work too.
- In-game settings menu (the gear, top right, as in the Halo 3 port) and a performance overlay: fps, frame time graph, GPU time per frame, CPU time per thread, memory and heat.
- The launcher turns with the device; the game plays in landscape.

At the 60 fps setting the test iPad averages about 35 to 37 fps. At the 30 fps setting it holds a steady 30. A 40 fps setting is coming in the next build (see "Next").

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
| Memory | About 4.2 GB taken by the game at its peak; at least 8.5 GB still free the whole time |

### Memory over time (same session)

The app logs how much memory iOS still lets it use, every 5 seconds (every 30 after ten minutes). On this 12 GB iPad that is about 10.75 GB when the game starts. What the game takes is the drop from there.

| Time played | Still free | Taken by the game |
|---|---|---|
| Start | 10,753 MB | 0 |
| 1 min (level loaded) | 9,748 MB | 1.0 GB |
| 5 min | 9,459 MB | 1.3 GB |
| 8 min (second level) | 8,673 MB | 2.1 GB |
| 10 min | 8,715 MB | 2.0 GB |
| 15 min | 8,566 MB | 2.2 GB |
| 19 min (end) | 8,513 MB | 2.2 GB |

- **Minimum free:** 8,513 MB, at the end (19 min). **Maximum taken:** 4.24 GB.
- About 1 GB goes as the first level loads, and the second level adds about another gigabyte. After that it stays almost flat: only about 200 MB more over the last 10 minutes.
- iOS never warned about memory and never closed the game.

### The longest sessions so far

All on the same A20 Pro iPad (12 GB), 4 to 6 December 2026, from the app's own logs. Frame rates come from the game log in 10-second windows; for some sessions it covers only part of the time played.

| Date | Played | Setting | Average fps (lowest 10 s) | Memory taken, peak (when) | Crash |
|---|---|---|---|---|---|
| 6 Dec | 19 min 27 s | 30 fps, MetalFX | 29.5 (19.7) | 3.24 GB (19 min) | none |
| 5 Dec | 11 min 42 s | 30 fps, MetalFX | 29.9 (24.2), first 5 min | 2.65 GB (5 min) | none |
| 5 Dec | 10 min 48 s | 60 fps, Balanced | not measured (early build) | 2.96 GB (6 min) | none |
| 5 Dec | 10 min 33 s | 60 fps, Best look | 37.5 (23.3) | 2.36 GB (2 min) | none |
| 5 Dec | 9 min 33 s | 60 fps, Best look | 34.9 (22.0) | 2.30 GB (4 min) | none |

- At the 30 fps setting the game holds 30. At the 60 fps setting it lands between 35 and 37 on average, with dips into the low 20s in big scenes.
- Memory is never the limit: the most any session took was 2.24 GB, with 8.5 GB or more still free.
- In about 60 launches over these three days, two early test builds (5 December, before build 13) crashed in the GPU command processor. That crash hasn't come back since.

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

## Next (built, not yet tested on the iPad)

- **40 fps setting:** a third choice between the console's 30 and 60. Sessions at the 60 fps setting average 35 to 37, so 40 is closer to what the iPad really reaches, and it runs cooler than 60. On a 120 Hz screen every frame stays up for exactly 3 refreshes. At 40 fps the game logic also runs 40 times a second, scaled the same way as the upstream project's 60 fps mode. Experimental until it's been played.
- **Launcher in the Halo 3 port's style:** a full-screen menu (Play, Play style, Display, Controls, Performance, Game files, Look, Device), each item opening a panel. It has a background of your choice (Photos, or your own pictures in Files) and can be used with a controller. The old list stays available under Look > Launcher style.

## Known issues

- **Frame rate at the 60 fps setting:** about 35 to 37 fps on average, dipping into the low 20s in big scenes. The GPU and the game's two main threads (game logic and rendering) are near their limit. 30 fps holds steady.
- **Short hitches:** a few stutters of 100 to 225 ms during play. Their cause isn't known yet; they don't come from shader compiles.
- **Late pop-in:** the first time something new is drawn, it can appear about a second late while its pipeline compiles in the background. Each pipeline is saved, so it happens only once.
- **Only 720p:** 1440p and 4K stayed on a black screen, so the launcher no longer offers them.
- **iPhone:** supported by the app but not tested on an iPhone yet. Phones with less memory may close the game.
- **Leaving the game closes the app:** the runtime can't shut down and start the game again in the same process.
- **No online play:** Xbox Live features aren't available.
- **Startup log errors:** a few memory allocation errors appear while loading. The game runs normally after them.

## Status

Work in progress, for personal use. No builds, game files or recompiled code are published, and none will be provided on request.
