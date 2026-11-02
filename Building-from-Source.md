# Building from Source

OpenXMB uses CMake 3.28+, Ninja and C++23 modules. You need **Clang** with a matching `clang-scan-deps`. GCC 13 and MSVC aren't supported because shader and resource embedding uses `#embed`.

| Platform | Compiler |
| --- | --- |
| Linux | Clang 19 (CI uses GCC 14's standard library) |
| macOS | Homebrew `llvm@20` |
| Windows | LLVM/Clang 20 + Visual Studio 2022 Build Tools + Windows SDK |

The build fetches AuroreEngine automatically at a pinned revision.

## Linux (Ubuntu 24.04 / SynOS)

```sh
sudo apt update
sudo apt install build-essential git cmake ninja-build pkg-config \
    clang-19 clang-tools-19 g++-14 libvulkan-dev vulkan-utility-libraries-dev glslang-tools spirv-tools \
    libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev \
    libavcodec-dev libavformat-dev libavutil-dev libswscale-dev libswresample-dev \
    libglm-dev libfreetype-dev libharfbuzz-dev libxmp-dev gettext libfmt-dev libarchive-dev zlib1g-dev \
    libx11-dev libxtst-dev poppler-utils

# Optional: embedded WebKit browser
sudo apt install libwebkit2gtk-4.1-dev libgtk-3-dev

git clone https://github.com/phenom64/OpenXMB.git
cd OpenXMB
CC=clang-19 CXX=clang++-19 cmake --preset default
cmake --build --preset default
sudo cmake --install build/default   # optional
```

## macOS

```sh
brew install cmake ninja pkg-config llvm@20 ffmpeg libxmp sdl2 sdl2_image sdl2_mixer \
    gettext fmt freetype harfbuzz glm libarchive zlib vulkan-loader glslang molten-vk poppler

git clone https://github.com/phenom64/OpenXMB.git
cd OpenXMB
LLVM_PREFIX=$(brew --prefix llvm@20)
export PATH="$LLVM_PREFIX/bin:$PATH"
CC="$LLVM_PREFIX/bin/clang" CXX="$LLVM_PREFIX/bin/clang++" cmake --preset default
cmake --build --preset default
cmake --install build/default --prefix "/Applications/OpenXMB"   # optional
```

The launcher script finds `MoltenVK_icd.json` automatically. If your packages are outside the usual Homebrew prefixes, pass `-DOPENXMB_APPLE_PREFIXES=/path/a;/path/b`.

## Windows

1. Install LLVM (with `clang++` and `clang-scan-deps` on `PATH`), Visual Studio 2022 Build Tools ("Desktop development with C++"), Git, CMake, Ninja and the [Vulkan SDK](https://vulkan.lunarg.com/).
2. Set up vcpkg and point `VCPKG_ROOT` at it. The manifest (`vcpkg.json`) installs the dependencies automatically.

```powershell
git clone https://github.com/phenom64/OpenXMB.git
cd OpenXMB
$env:VCPKG_ROOT = "<path-to-vcpkg>"
cmake --preset windows-vcpkg
cmake --build --preset windows-vcpkg
cmake --install build/windows-vcpkg --prefix "C:/OpenXMB"   # optional
```

## Presets

| Preset | Purpose |
| --- | --- |
| `default` | Release, all desktop integrations on. Output: `build/default` |
| `dev` | Debug with `compile_commands.json` |
| `ci` | Release used by `scripts/headless-smoke.sh` |
| `windows-vcpkg` | Windows Release via vcpkg |
| `windows-local-aurore` | Windows Release against `%USERPROFILE%/Developer/AuroreEngine` |
| `windows-vcpkg-dev` | Windows Debug against a local AuroreEngine |
| `windows-native`, `windows-native-c`, `windows-native-dev` | Self-discovering LLVM/SDK/vcpkg toolchain, tests on |

## CMake options

| Option | Direct-CMake default | `default` preset |
| --- | --- | --- |
| `ENABLE_VIDEO_PLAYER` | ON | ON |
| `ENABLE_BROWSER` | OFF | ON |
| `ENABLE_DISC_MEDIA` (alpha) | OFF | ON |
| `ENABLE_LIBRETRO` (alpha) | OFF | ON |
| `INTERFACE_FX_DEBUG` | OFF | OFF |

Other useful variables:

- `AUROREENGINE_LOCAL=/path/to/AuroreEngine` builds against a local engine checkout. The `windows-local-aurore` preset sets this for you.
- `OPENXMB_APPLE_PREFIXES` adds extra macOS dependency prefixes.

## Fonts for development builds

Release builds download pinned Noto fonts. For full script coverage in a dev build, run:

```sh
python3 scripts/ci/fonts.py --build-dir build/default
```

See [[Testing and Releases]] for running the test suite.
