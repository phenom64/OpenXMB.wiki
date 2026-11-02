# Architecture

OpenXMB is a C++23 modules application (`.cppm` interface units) built with CMake and Ninja. Rendering goes through **AuroreEngine**, a Vulkan library based on dreamrender. SDL2 handles windows, input and audio mixing. FFmpeg decodes media.

## Repository layout

| Path | Contents |
| --- | --- |
| `src/main.cpp` | Entry point and command-line parsing |
| `src/app/` | Shell, main menu, components, layers and input bindings |
| `src/menu/` | Crossbar menus: applications, files, settings, users and media previews |
| `src/programs/` | Full-screen programs: music and video players, image/text/document viewers, settings centre, theme manager, library manager, About |
| `src/xmb/` | XMB presentation, including the procedural wave |
| `src/render/` | Shaders, render components, the Flow visualiser and video colour conversion |
| `src/music/`, `src/photos/`, `src/media/` | Libraries, playback, queues and the media clock |
| `src/themes/` | Theme import, P3T parsing and theme application |
| `src/integrations/` | Browser, libretro host, disc playback and desktop tools |
| `src/modules/` | Optional feature modules (`browser`, `disc`, `libretro`) |
| `src/localization/` | gettext catalogs, locale handling and font selection |
| `src/dialogs/`, `src/documents/`, `src/desktop/`, `src/settings/` | Dialog state machine, document rendering, desktop library and settings |
| `src/config.cpp`, `src/config.cppm` | Loading, migrating and saving `config.json` |
| `include/openxmb/` | Public headers, including the theme format |
| `interfaceFX/` | Graphics, typeface and audio resources (`GraphicsServer`, `TypefaceServer`, `AudioServer`) |
| `shaders/` | GLSL shaders, compiled with `glslangValidator` and embedded with `#embed` |
| `assets/` | Shell icons, sounds and fallback artwork |
| `po/` | Translations for 12 languages |
| `tests/` | Unit tests and Python smoke tests, grouped by area |
| `scripts/` | Launcher template, smoke tests, CI and packaging scripts |
| `tools/` | Asset, licensing and XMB tooling |
| `cmake/` | CMake modules and toolchains |

## Rendering notes

- The procedural wave uploads about 7 KB of spline data per frame and draws the ribbon in one indexed draw. Sparkles use one instanced draw.
- Text shadows and glow are baked into the glyph atlas, so each text draw samples a single texture.
- Blur targets are allocated per frame slot, and only when first used.
- Video frames are uploaded as YUV and converted on the GPU. Background video decoding runs on a bounded worker thread, never on the render thread.

## Optional features

`ENABLE_BROWSER`, `ENABLE_DISC_MEDIA`, `ENABLE_LIBRETRO` and `ENABLE_VIDEO_PLAYER` each switch a module and its helper programs on or off. See [[Building from Source]].

## Origins

The base is derived from [XMBShell](https://github.com/JnCrMx/xmbshell). Some media and emulation code comes from [RetroArch](https://github.com/libretro/RetroArch).
