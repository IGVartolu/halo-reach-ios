# Changelog

Builds of a personal, unofficial project. No builds are published.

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
