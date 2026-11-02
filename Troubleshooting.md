# Troubleshooting

### macOS says the app can't be opened
The build is ad-hoc signed and not notarised. Approve it in **System Settings → Privacy & Security**.

### Black screen or Vulkan errors at startup
- Check that your GPU supports Vulkan 1.2 and that `vulkaninfo` runs.
- On macOS, MoltenVK must be installed. The launcher looks for `MoltenVK_icd.json`, or you can set `VK_ICD_FILENAMES` yourself.
- On Linux, install your vendor's Vulkan driver (for example `mesa-vulkan-drivers`).

### The portable Linux build won't start
- You need glibc 2.39 or newer. Check with `ldd --version`.
- Run the `OpenXMB` launcher, not `bin/XMS.bin`.
- If the folder's path contains a colon, move it somewhere else.

### The embedded browser fails on Linux
- Install `bwrap` and `xdg-dbus-proxy`, and make sure EGL works.
- On Ubuntu with restricted user namespaces, run `./print-apparmor-profile` (portable build) and install the profile it prints.
- The browser needs X11 or XWayland. Native Wayland input isn't supported yet.

### Settings changes don't stick
- Check whether `OPENXMB_CONFIG_READ_ONLY` is set.
- In a sandbox with a read-only home directory, set writable `XDG_CONFIG_HOME` and `XDG_DATA_HOME`, or set `OPENXMB_DATA_DIR`.

### A libretro core shows an error instead of the game
Only software-rendering cores are supported. Cores that need a hardware context are rejected on purpose.

### The build fails with module or `#embed` errors
Use Clang 19 or newer with a matching `clang-scan-deps`. GCC 13 and MSVC aren't supported. See [[Building from Source]].

### Some languages show boxes instead of text in a dev build
Run `python3 scripts/ci/fonts.py --build-dir build/default` to download the full Noto font set.

### Reporting a bug
Open an [issue](https://github.com/phenom64/OpenXMB/issues) and include your OS, GPU and driver version, the OpenXMB version, and the log output.
