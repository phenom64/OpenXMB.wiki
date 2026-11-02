# Command-Line Options

The binary is `XMS.bin` (`XMS.bin.exe` on Windows). On Linux and macOS, start it through the launcher, which sets the asset and locale paths.

| Flag | Meaning |
| --- | --- |
| `--width N`, `--height N` | Window size |
| `--no-fullscreen` | Start in a window |
| `--background-only` | Render only the background |
| `--interfacefx-debug` | Show interface debug overlays, such as the font atlas |
| `--force-dir DIR` | Use `DIR` as the media root for this run only |
| `--open-media FILE` | Open a file in its built-in viewer after startup |
| `--open-panel NAME` | Open a panel after startup |

## `--force-dir`

Points Music, Photos and Videos at a single folder for the current run, without changing your saved library paths. `DIR` can be either:

- a home-style folder containing `Music`, `Pictures` or `Photos`, and `Videos` or `Movies` (lowercase names work too), or
- a flat folder of mixed media.

```sh
./OpenXMB --force-dir "/path/to/demo home"
XMS.bin.exe --force-dir="E:\Test Media"
```

The folder must already exist.

## `--open-panel`

Accepted names: `settings`, `themes`, `users`, `games`, `custom`, `friends`, `account`, `trophies`, `browser`, `emulation`, `discs`, `system`.

## Helper programs

| Program | Purpose |
| --- | --- |
| `openxmb-retro` | libretro host. See [[Desktop Integrations]] |
| `openxmb-web` | Embedded WebKitGTK browser surface on Linux/X11 |
