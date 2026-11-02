# Configuration

OpenXMB keeps its settings in `config.json`. You can change most of them from **Settings** inside the shell. This page covers the file itself.

## Where the file lives

At startup OpenXMB uses the first of these that exists:

1. The file named by `OPENXMB_CONFIG`. Setting this also skips restoring the active profile.
2. The active profile's settings.
3. Saved user settings in the user configuration directory.
4. The packaged default [`config.json`](https://github.com/phenom64/OpenXMB/blob/master/config.json).

| Platform | User configuration directory |
| --- | --- |
| Linux | `$XDG_CONFIG_HOME/openxmb`, or `~/.config/openxmb` |
| macOS | `~/Library/Application Support/OpenXMB` |
| Windows | `%LOCALAPPDATA%/OpenXMB` |

Changes are saved to the active profile, to the `OPENXMB_CONFIG` file, or to the user configuration directory if neither is in use. Set `OPENXMB_CONFIG_READ_ONLY=1` to stop OpenXMB writing changes.

## Main settings

### `shell`

| Key | Example | Meaning |
| --- | --- | --- |
| `background-type` | `"original"` | `original` (procedural ribbon), `wave` (classic), `color`, `image` or `video` |
| `background-color` | `"#1e1e1e"` | Solid background colour |
| `background-image` | `""` | Image used when `background-type` is `image` |
| `wave-color` | `"#ffffff"` | Wave colour |
| `theme-colour-mode` | `"original"` | `original` uses the monthly colours. Any other value uses `theme-custom-colour` |
| `theme-custom-colour` | `"#a64da6"` | Custom theme colour |
| `theme-month-colours` | 12 hex values | Colour for each month, January first |
| `theme-month-time-colours` | 12 × 24 hex values | Colour for each month and hour |
| `font-path` | `"default"` | Path to a font file, or `default` |
| `date-time-format` | `"%a %d %b %H:%M"` | `strftime`-style clock format |
| `language` | `"en"` | UI language code (see `po/LINGUAS`) |
| `pictures-path`, `music-path`, `videos-path` | `"~/Music"` | Media library folders |
| `excluded-applications` | `["foo.desktop"]` | `.desktop` entries to hide from Applications |
| `hide-power-options`, `hide-login1-options` | `false` | Hide the power and session entries |
| `autostart` | `false` | Start with the desktop session |

### `controller`

| Key | Default | Meaning |
| --- | --- | --- |
| `type` | `"auto"` | Controller artwork and layout |
| `rumble` | `true` | Vibration |
| `analog-stick` | `true` | Navigate with the analogue stick |
| `cursor-speed` | `1.0` | Pointer speed when controlling the browser (0.1 to 4.0) |

### `render`

| Key | Default | Meaning |
| --- | --- | --- |
| `vsync` | `true` | Vertical sync |
| `max-fps` | `100` | Frame-rate cap |
| `sample-count` | `4` | MSAA samples (1 turns MSAA off) |
| `show-fps`, `show-mem` | `false` | Debug overlays |
| `icon-glass-refraction` | `true` | Glass effect on icons |

## Environment variables

| Variable | Purpose |
| --- | --- |
| `OPENXMB_CONFIG` | Use a specific config file |
| `OPENXMB_CONFIG_READ_ONLY` | Don't save configuration changes |
| `OPENXMB_DATA_DIR` | Override the user data directory (profiles, libraries, cores, saves) |
| `XMB_ASSET_DIR` | Asset directory (the Unix launcher sets this) |
| `XMB_LOCALE_DIR` | Translation catalog directory (the Unix launcher sets this) |
| `OPENXMB_BROWSER` | Browser executable for the external browser fallback |
| `OPENXMB_CORE_DIR` | Extra directory to search for libretro cores |
| `OPENXMB_RETRO_HOST` | Path to the `openxmb-retro` host |
| `OPENXMB_IFXDEBUG` | Turn on interface debug overlays |
| `OPENXMB_STARTUP_TRACE` | Log startup timing |
| `XDG_CONFIG_HOME`, `XDG_DATA_HOME` | Standard Linux config and data roots |

## Profiles

Each local profile has its own settings, themes and libraries. Create or switch profiles from the Users menu.
