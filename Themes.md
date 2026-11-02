# Themes

Open **Settings → Theme Settings → Theme Library** to import, preview and apply themes.

## Supported formats

- **Native OpenXMB packs**: a `.zip` or folder with `theme.json` at its root. One enclosing folder is also accepted.
- **MaXMB** custom theme ZIPs, background/overlay playlists, icon sets and sound-effect sets.
- **PS3 `.p3t`** themes: static backgrounds, GIM images, sound effects and a subset of RAF scenes. Unsupported scene features show up in the library's diagnostics. OpenXMB doesn't try to guess them.

Imported originals are never modified. You can choose which parts to apply (background, icons, sounds, colours), save presets, capture your current look as a custom theme, export it as a ZIP, and undo everything with **Restore Original Appearance**.

To import several packs at once, copy them into the profile's theme inbox and choose **Import inbox**.

## Making a native theme

```json
{
  "format": "openxmb-theme",
  "version": 1,
  "name": "Blue Night",
  "author": "Your name",
  "background": "media/background.png",
  "preview": "media/preview.png",
  "icons": {"icon_game.png": "icons/icon_game.png"},
  "sounds": {"cursor": "sounds/cursor.ogg"},
  "settings": {"backgroundColor": "#102040", "iconColor": "#ffffff"},
  "animation": {
    "frames": [
      {"file": "media/background.png", "duration_ms": 5000},
      {"file": "media/second.png", "duration_ms": 5000}
    ],
    "layers": [{
      "file": "media/glow.png",
      "duration": 10,
      "keys": [
        {"time": 0, "x": 0, "y": 0, "opacity": 0},
        {"time": 5, "x": 0.1, "y": 0, "opacity": 1},
        {"time": 10, "x": 0, "y": 0, "opacity": 0}
      ]
    }]
  }
}
```

- Paths are relative to the pack. MaXMB `file:` paths also work.
- `frames` loop the background using their durations. A video path plays as a background video.
- `layers` use normalised screen coordinates. `width`, `height` and `opacity` default to 1. Keyframes interpolate linearly, and `duration` sets the loop length. `show_start` and `show_end` limit when a layer is visible within the loop.
- Icon sets can include `Music Player`, `Video Player` and `Photo Viewer` subfolders.

## Import limits

| Limit | Default |
| --- | --- |
| Compressed input | 128 MiB |
| Expanded resources | 512 MiB |
| Single resource | 64 MiB |
| Archive entries | 4096 |
| Image dimension | 4096 px |

OpenXMB rejects archives that contain links, path traversal, duplicate names, invalid references or oversized resources. A failed import never replaces an installed theme.

Full reference: [include/openxmb/themes/FORMAT.md](https://github.com/phenom64/OpenXMB/blob/master/include/openxmb/themes/FORMAT.md).
