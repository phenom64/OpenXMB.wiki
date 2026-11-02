# Desktop Integrations

The shell has Browser, Emulation, Optical Media and Desktop Tools panels. The `default` build preset turns them all on (see [[Building from Source]]).

## Browser

- **Linux/X11**: if `libwebkit2gtk-4.1-dev` and `libgtk-3-dev` are installed at build time, the `openxmb-web` helper embeds a sandboxed WebKit view inside the shell.
- **Windows**: embeds WebView2.
- **Fallback**: opens a dedicated Chromium, Chrome or Firefox profile, or else the system default browser. Set `OPENXMB_BROWSER` to pick one.

Keyboard: **Ctrl+L** opens the address bar, **F5** reloads, **Alt+Left/Right** moves through history, and **Esc** goes back to the crossbar.

Controller (dedicated sessions):

| Input | Action |
| --- | --- |
| Left stick | Move pointer |
| Right stick, Up/Down | Scroll |
| A | Click |
| Back | Context menu |
| Left / Right | History back / forward |
| X / Left shoulder | Tab / Shift+Tab |
| Right shoulder | Enter |
| Y | On-screen keyboard |
| Start | Address entry |
| B | Close and return to the crossbar |

OpenXMB never turns off the browser sandbox. Native Wayland apps may reject injected input, and on macOS the app needs Accessibility permission.

## Emulation

OpenXMB runs **software-rendering libretro cores** in a separate `openxmb-retro` window. No cores, ROMs or BIOS files are included.

OpenXMB looks for cores in these places:

- the `OpenXMB/cores` folder in the user data directory
- the standard system libretro folders
- a `cores` folder next to the executable
- `OPENXMB_CORE_DIR`

BIOS files go in the `retro/system` subfolder of the user data directory. Cores that need a hardware rendering context are rejected with an error message.

| Keyboard | Action |
| --- | --- |
| Arrows | D-pad |
| Z / X / A / S | Face buttons |
| Shift / Enter | Select / Start |
| Q / E | Shoulders |
| Space | Pause |
| F2 | Reset |
| F5 / F8 | Save / load state |
| F12 | Screenshot |
| Esc | Exit |

On a controller, **Guide** exits. Hold **Back** and press X to pause, Y to reset, L/R to save/load a state, A for a screenshot, or Start to exit.

```sh
openxmb-retro --core /path/to/core.so --content /path/to/game.rom
```

## Optical media

OpenXMB detects audio CDs and mounted DVD (`VIDEO_TS`) or Blu-ray (`BDMV/STREAM`) discs. Playback uses mpv or VLC. If neither is installed, FFplay can play an unencrypted stream. Protected discs aren't supported.

## Desktop Tools

- **Screenshot**: uses ImageMagick on X11, the system tool on macOS, and GDI+ on Windows.
- **Start at login**: writes your user's autostart entry, LaunchAgent or Run registry value.

Full reference: [docs/desktop-integrations.md](https://github.com/phenom64/OpenXMB/blob/master/docs/desktop-integrations.md).
