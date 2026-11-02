# Roadmap

Status as of 0.3.0 Beta 3. "Implemented" means the feature exists; it hasn't been fully validated on target hardware yet. [milestones.txt](https://github.com/phenom64/OpenXMB/blob/master/milestones.txt) is the source of truth.

| Milestone | Status | Remaining work |
| --- | --- | --- |
| M1: Shell and configuration | ✅ Implemented | Installation and runtime checks on every platform |
| M2: Menus, fonts and icons | ✅ Implemented | Visual and platform refinement |
| M3: Music and visualiser | ✅ Implemented | Long-playback testing, wider audio ducking |
| M4: Video player | 🏗️ Partial | Hardware decoding on devices, bitmap subtitles |
| M5: Emulation | 🏗️ Partial | Hardware-context libretro cores |
| M6: Browser | 🏗️ Partial | More platforms, native Wayland input |
| M7: Disc media | 🏗️ Partial | More drives and formats. Protected playback is unsupported |
| M8: Performance and release | 🏗️ Partial | Release checks and real-hardware measurements |

## Not yet validated

- 60 FPS at 1080p on a mid-range integrated GPU.
- Music and video playback without dropouts on target hardware.
- Emulation, browser and optical-media support across devices.

## Deferred

- OpenGL ES renderer
- H700 / RG34XX handheld support and a handheld distribution

## Out of scope

The account, friend and trophy screens use local data only. OpenXMB doesn't implement an online console network.
