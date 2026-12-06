# Changelog

Builds of a personal, unofficial project. No builds are published.

## Next (built, not yet tested on the iPad)
- **40 fps:** a third frame rate in the launcher, between 30 and 60 (experimental).
- **Launcher in the Halo 3 port's style:** a full-screen menu with panels, a background picture of your choice and controller support. The old list stays available under Look > Launcher style.
- **README:** memory use over a 19-minute session, and the five longest sessions so far (time played, frame rate, memory, how they ended).

## 1.1.0
- **Rotation fixed:** the game now stays in landscape during play, as in the Halo 3 port. Turning the iPad upright no longer switches the game to portrait, and turning it back no longer leaves a stretched picture with oval buttons.
- **New settings button and menu, as in Halo 3:** a gear at the top right opens a menu under it with Edit controls, Look speed, Button size, Button style (Clear or Xbox colours), Aim while firing, Invert look, Touch controls, Performance HUD and Reset control layout.
- **Multitasking works on the first swipe:** swiping up for the home screen or app switcher, or down for Control Center and notifications, no longer needs several tries during play (the game held back every screen edge).
- **Cleaner launcher:** removed VSync (iOS only offers one present mode, so the switch never did anything), the resolution choice (only 720p boots), "Pause in the background" (the game always pauses there) and two technical info rows.
- **Play session report:** 19 minutes 27 seconds on an A20 Pro iPad at the 30 fps setting averaged 29.5 fps (median 30) with no crash. The hitches came from first-time shader compiles, and the iPad stayed at "fair" heat or below. See "Measured" in the README.

## 1.0.0 (build 21)
- iPhone support checked: the game window no longer asks iPhones for upside-down portrait.
- The left stick follows your finger: drag past the ring and the whole stick moves along.

Known issues: see the "Known issues" section of the README.

## Build 20
- App is named "Halo Reach" with a new icon; version 1.0.0.
- Floating left stick: touch anywhere on the free left side and the stick centres under your finger.
- Rotation: tried keeping the game window in front after turning from portrait to landscape. Rotation is still buggy (see Known issues).
- Resolution choices are relabelled. Only 720p boots so far.

## Build 19
- No more one-second freezes in new areas. New pipelines compile in the background and the frame no longer waits for them.
- Look speed now goes up to 4×.

## Build 18
- New in-game settings panel replaces the system menu, which could get stuck over the game.
- A memexport warning that was logged hundreds of times a second now appears once.
- Timing of slow shader and pipeline builds is written to the log.

## Build 17
- Water is drawn: tessellated triangle patches are enabled, with a "Draw water" switch.
- Performance overlay shows GPU time per frame and CPU time per thread. Summaries go to the log.

## Build 16
- MetalFX upscaling is synchronised with Vulkan on the GPU, which removes the blocky squares.

## Earlier builds
- First boot of the retail game on iPad, then the launcher, touch controller, controller support, MetalFX upscaling, and pausing in the background without losing the GPU.
