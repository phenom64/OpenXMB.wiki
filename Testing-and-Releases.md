# Testing and Releases

## Running tests

```sh
cmake --preset default
cmake --build --preset default
ctest --test-dir build/default --output-on-failure
```

### Smoke tests

| Script | What it checks |
| --- | --- |
| `scripts/headless-smoke.sh` | Configures, builds and stages an install in `build/ci/stage`, then checks the launcher, binary, config, fonts, icons and sounds |
| `python3 scripts/desktop-smoke.py --app build/default/XMS.bin --keep-going` | Generates test media, then checks decoded pixels, motion, controls and persistence. Saves screenshots, logs and `report.json` |
| Same, with `--native-window` | Runs the same checks in a real window. Needs Xvfb, XTest and ImageMagick |
| `tests/xmb/startup_smoke.py` | Startup audio and warning-dismissal timing |

The desktop smoke test needs Pillow and the FFmpeg command-line tools. If Tesseract is installed, it also checks visible text. Headless media tests set `AUROREENGINE_HEADLESS_AUDIO=1`.

## CI

The **Build, test and release** workflow ([`release.yml`](https://github.com/phenom64/OpenXMB/blob/master/.github/workflows/release.yml)) runs on every push to `master` and builds:

- an Ubuntu 24.04 DEB
- a Windows x86-64 portable ZIP
- macOS arm64 and x86-64 builds, merged into a universal DMG
- a portable Linux archive, tested on Ubuntu, Fedora and Arch

It doesn't create tags or releases.

## Publishing a release

1. Find a successful push run of **Build, test and release** for the exact `master` commit:
   ```sh
   gh run list --workflow release.yml --branch master --limit 20
   gh run view <RUN_ID>
   ```
2. Dispatch **Publish validated release** with that run ID and the full commit SHA:
   ```sh
   gh workflow run publish-validated-release.yml --ref master \
     -f run_id=<RUN_ID> -f approved_sha=<FULL_SHA>
   ```

The publish workflow checks that the run, its platform jobs and current `master` all match the approved SHA. It then verifies the four checksums, creates the tag, and publishes once the draft release contains exactly the verified assets.

If only the portable Linux check failed, **Recheck portable Linux archive** tests the existing artifact again without rebuilding:

```sh
gh workflow run recheck-linux-portable.yml --ref master -f run_id=<BUILD_RUN_ID>
```

A recheck can't approve a release on its own. The full workflow still has to pass at the release commit.

More detail: [docs/desktop-release.md](https://github.com/phenom64/OpenXMB/blob/master/docs/desktop-release.md).
