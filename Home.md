# OpenXMB

**OpenXMB** is an open-source, cross-platform reimagining of the XrossMediaBar (XMB) interface. It's written in C++23 modules, renders with Vulkan through [AuroreEngine](https://github.com/phenom64/AuroreEngine), and uses SDL2 for windowing and input. It runs on SynOS and other Ubuntu-based distributions, macOS and Windows.

Current version: **0.3.0 Beta 3**. See the [release notes](https://github.com/phenom64/OpenXMB/blob/master/docs/releases/v0.3.0-beta.3.md).

![OpenXMB home menu](https://raw.githubusercontent.com/phenom64/OpenXMB/master/docs/screenshots/rsx26/desktop.png)

## Start here

| I want to... | Page |
| --- | --- |
| Download and run a release | [[Installing]] |
| Build from source | [[Building from Source]] |
| Change settings or file locations | [[Configuration]] |
| Use command-line flags | [[Command-Line Options]] |
| Install or make a theme | [[Themes]] |
| Use the browser, emulation or disc playback | [[Desktop Integrations]] |
| Understand the code layout | [[Architecture]] |
| Run tests or publish a release | [[Testing and Releases]] |
| See what's done and what isn't | [[Roadmap]] |
| Fix a problem | [[Troubleshooting]] |

## Features at a glance

- Navigable XMB crossbar with a procedural wave background, sparkles, and theme colours that change by month and time of day.
- Menus for Settings, Photos, Music, Videos, Games and Applications. Applications are discovered from `.desktop` files.
- Music player with playlists, queueing, shuffle/repeat and the Wave and Flow visualisers.
- FFmpeg video player with GPU YUV conversion, audio and text subtitle selection, speed control and frame stepping.
- Photo viewer, text viewer, and a PDF/CBZ/CBT document viewer.
- Theme import for native ZIP packs, MaXMB packs and a subset of PS3 `.p3t` themes.
- Optional embedded browser (WebKitGTK on Linux/X11, WebView2 on Windows), libretro emulation host and optical-disc playback.
- Twelve UI languages with live switching.

## Licence

GPLv3. Large parts derive from [XMBShell](https://github.com/JnCrMx/xmbshell) by JCM. AuroreEngine components adapted from [dreamrender](https://github.com/JnCrMx/dreamrender) remain under MPL 2.0. Some media and emulation code is reused from [RetroArch](https://github.com/libretro/RetroArch). See [LICENSE](https://github.com/phenom64/OpenXMB/blob/master/LICENSE).
