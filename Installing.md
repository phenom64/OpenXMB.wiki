# Installing

Prebuilt packages are attached to each [GitHub release](https://github.com/phenom64/OpenXMB/releases). For 0.3.0 Beta 3:

| Platform | File |
| --- | --- |
| Ubuntu 24.04 / SynOS, x86-64 | `openxmb_0.3.0.beta.3_amd64.deb` |
| Linux x86-64, portable | `OpenXMB-0.3.0-beta.3-linux-x86_64.tar.gz` |
| Windows 10/11 x86-64, portable | `OpenXMB-0.3.0-beta.3-windows-x86_64.zip` |
| macOS 15+, Intel and Apple silicon | `OpenXMB-0.3.0-beta.3-macos-universal.dmg` |

Check downloads against `SHA256SUMS` in the release assets:

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

Every platform needs a Vulkan 1.2 capable GPU and driver (MoltenVK on macOS).

## Ubuntu / SynOS (DEB)

```sh
sudo apt install ./openxmb_0.3.0.beta.3_amd64.deb
```

The package lists its runtime dependencies and is built on Ubuntu 24.04.

## Portable Linux

```sh
tar xf OpenXMB-0.3.0-beta.3-linux-x86_64.tar.gz
./OpenXMB-0.3.0-beta.3-linux-x86_64/OpenXMB
```

- Needs glibc 2.39 or newer, a host Vulkan driver and a desktop session. FUSE isn't required.
- Always use the `OpenXMB` launcher, not `bin/XMS.bin`, and keep the extracted folder together.
- The Linux library loader can't handle paths that contain a colon (`:`).
- The embedded browser uses X11/XWayland and needs host `bwrap`, `xdg-dbus-proxy`, a working EGL driver and system CA certificates.
- Some systems restrict unprivileged user namespaces (recent Ubuntu, for example). On those, run `./print-apparmor-profile` and have an administrator install the profile it prints. Regenerate it if you move the folder.

Details: [docs/linux-portable.md](https://github.com/phenom64/OpenXMB/blob/master/docs/linux-portable.md).

## Windows

Extract the ZIP anywhere and run `XMS.bin.exe`. Assets live in the `shell` folder and translations in `locales`, next to the executable. The embedded browser uses WebView2.

## macOS

Open the DMG and drag OpenXMB to Applications. The app has an ad-hoc signature and isn't notarised, so you may need to approve the first launch in **System Settings → Privacy & Security**.

## Next steps

- [[Configuration]] to set your media folders.
- [[Command-Line Options]] to try `--force-dir` with a demo media folder.
