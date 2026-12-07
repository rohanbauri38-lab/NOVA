# ROOTNOVA

A premium UI redesign of the **Temporary Root** app (ROOTNOVA branding) (`build.bytes.temproot` v1.0) —
temporary (reboot-surviving-until-reboot) root for Android via the DirtyFrag
kernel vulnerability, handing off to a KernelSU-family manager.

Rebuilt from the upstream open-source release (Apache-2.0, tag `v1.0`) with a
**totally different v2 UI**: light material theme (`#F4F6F8`) with emerald green
accents (`#059669`), a new **terminal `>_` app icon**, white cards, and a
dark terminal-style console — while every original feature keeps working.

**All original functions are kept:**

- Device compatibility check (kernel, security patch, exploit viability)
- One-tap **Start / Stop Temporary Root** (loads/unloads the exploit, no reboot needed)
- KernelSU manager detection (Official KernelSU, KernelSU-Next, BakaSU,
  SukiSU-Ultra, Samsung KernelSU + any custom installed manager with `libksud.so`)
- In-app **Download** of the latest manager APK from GitHub releases
  (standard / spoofed variant chooser) with direct install
- **Open manager** after success (optional, toggleable)
- DirtyFrag vulnerability info link, console log with copy/share,
  start-at-boot receiver, auto soft reboot, disable-KSU-modules safety toggle
- Native exploit engine (`libtemproot.so`) with embedded kernel modules for
  Android 12 → 17 (GKI 5.10 / 5.15 / 6.1 / 6.6 / 6.12 / 6.18)
- Device-protected storage prefs, direct-boot aware boot receiver

## Requirements

- Android Studio (Ladybug or newer) with **NDK** and **CMake** installed
  (SDK Manager → SDK Tools → NDK (Side by side) + CMake)
- JDK 17+ (bundled with Android Studio)
- `minSdk 32` device to run (arm64-v8a only)

## Build (local)

```bash
# debug APK
./gradlew :app:assembleDebug
# output: app/build/outputs/apk/debug/TemporaryRoot_1.0.apk
```

Release signing is optional: copy the Makefile's trick or just use debug.

> The 8 kernel modules in `app/src/main/jni/ko/` are already included (carved
> verbatim from the shipped v1.0 APK), so **no podman/DDK container build is
> needed** for a plain Gradle build. `splicehelper` is compiled automatically by
> CMake. Only `make all` (upstream path) would rebuild the LKMs via containers.

## Build (CI)

`.github/workflows/build.yml` builds the LKMs in DDK containers and assembles
the APK on every push — push this folder to GitHub and download the artifact.

## Install notes

- The package id is intentionally identical to the original
  (`build.bytes.temproot`) so every function (native paths, prefs, receiver)
  works unchanged. **Uninstall the original app first**, otherwise the
  signature mismatch blocks installation.
- Root here is *temporary*: it is gone after a reboot until you tap Start again.

## Structure

```
app/src/main/java/build/bytes/temproot/   MainActivity, SettingsActivity(+Fragment),
                                          BootReceiver, ExploitRunner, DirtyFragStrategy,
                                          BootImageInspector, ManagerInfo, helpers
app/src/main/jni/                        exp.c (exploit), bootstrap.c (soft reboot),
                                          elf_parser.c, splicehelper.c, ko/*.ko (8 KMIs)
app/src/main/res/                        layouts, drawables (terminal icon), themes (light + emerald)
lkm/                                     out-of-tree kernel module source (temproot.c)
```

Upstream project: `github.com/ShivamXD6/Temporary-Root` (tag `v1.0`), Apache-2.0.
