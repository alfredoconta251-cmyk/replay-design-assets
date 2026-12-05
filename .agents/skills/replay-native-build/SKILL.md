---
name: replay-native-build
description: Build and verify REPLAY's Tauri 2 Android APK, Linux desktop package, and Windows installers. Use when preparing local builds or a tagged GitHub release.
---

# REPLAY Native Build

Build REPLAY with its pinned toolchain and the target operating system's native
dependencies. Prefer this guide over improvising platform setup: Android
requires the Tauri CLI to own the Gradle invocation, Linux desktop builds need
WebKitGTK development libraries, and Windows installers must be built on
Windows.

This skill is stored in the `replay-design-assets` repository as a portable
build reference. Run its build commands from the root of the actual REPLAY app
repository, where `package.json` and `src-tauri/` exist. Do not run them from
the design-assets repository.

## What this guide produces

| Target | Build host | Artifact |
|---|---|---|
| Android ARM64, debug | Linux, macOS, or Windows with Android SDK/NDK | APK for testing and sideloading |
| Linux x86_64, release | Linux | `.deb` (tested); AppImage can also be requested |
| Windows x64, release | Windows | `.msi` and/or NSIS `.exe` |

The Android APK produced here is **not a Play Store release**. Store delivery
requires a release signing key and signing configuration managed outside the
repository. Do not commit keys, passwords, or keystores.

Windows packages must be compiled on a Windows runner. Do not attempt to
cross-compile Tauri Windows installers from Linux.

## Repository and toolchain checks

Start at the repository root and check the requested checkout before building:

```sh
git status --short --branch
git remote -v
```

The app build used these toolchain versions:

- Node: `24.22.2`
- Bun: `1.4.5`
- Rust: `1.100.1`
- JDK for Android: `17`
- Android SDK Platform: `37`
- Android Build Tools: `36.0.0`
- Android NDK: `27.2.12479018`
- CMake: `3.22.1`

Prefer the app repository's committed pins when present. Its dependency
lockfiles are `bun.lock` and `src-tauri/Cargo.lock`.

If `src-tauri/Cargo.lock` is absent, generate it with
`cargo generate-lockfile --manifest-path src-tauri/Cargo.toml`, validate with
`cargo metadata --locked --no-deps --manifest-path src-tauri/Cargo.toml`,
and commit the lockfile. Do not silently regenerate or discard a committed
lockfile during a release build.

Install dependencies reproducibly:

```sh
bun install --frozen-lockfile
npm run build
npm run lint
```

Set `VITE_API_BASE_URL` to the public backend origin if the packaged app must
connect to a hosted REPLAY backend. Do not put credentials in this variable.
Without it, the frontend uses its default relative API URLs.

## Android ARM64 APK

### Prerequisites

- JDK 17
- Android SDK command-line tools and accepted Android SDK licenses
- Android SDK Platform 37
- Android Build Tools 36.0.0
- Android NDK 27.2.12479018
- CMake 3.22.1
- Rust target `aarch64-linux-android`

Example setup on Linux using the official Android SDK command-line tools:

```sh
export JAVA_HOME="$HOME/.local/opt/jdk-17"
export ANDROID_HOME="$HOME/Android/Sdk"
export ANDROID_SDK_ROOT="$ANDROID_HOME"
export NDK_HOME="$ANDROID_HOME/ndk/27.2.12479018"
export ANDROID_NDK_HOME="$NDK_HOME"
export PATH="$JAVA_HOME/bin:$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$HOME/.cargo/bin:$PATH"

yes | sdkmanager --licenses
sdkmanager --install \
  "platform-tools" \
  "platforms;android-37" \
  "build-tools;36.0.0" \
  "ndk;27.2.12479018" \
  "cmake;3.22.1"

rustup target add aarch64-linux-android
```

The exact command-line tools download changes over time. Install the current
official Linux package from Android's SDK downloads page; keep the project
platform, Build Tools, NDK, CMake, and JDK versions above aligned with the
Android workflow.

### Build

Initialize the generated Android Studio/Gradle project once per checkout:

```sh
npm run tauri:android:init -- --ci
```

Always build through Tauri:

```sh
npm run tauri:android:build -- --debug --target aarch64 --apk --ci
```

Or invoke the local CLI directly:

```sh
./node_modules/.bin/tauri android build --debug --target aarch64 --apk --ci
```

Expected output:

```text
src-tauri/gen/android/app/build/outputs/apk/universal/debug/app-universal-debug.apk
```

The project may also produce an AAB at:

```text
src-tauri/gen/android/app/build/outputs/bundle/universalDebug/app-universal-debug.aab
```

Check the APK:

```sh
file src-tauri/gen/android/app/build/outputs/apk/universal/debug/app-universal-debug.apk
apksigner verify --verbose \
  src-tauri/gen/android/app/build/outputs/apk/universal/debug/app-universal-debug.apk
aapt dump badging \
  src-tauri/gen/android/app/build/outputs/apk/universal/debug/app-universal-debug.apk
```

The debug APK should have package `com.replay.library`, min SDK 24, and a valid
debug signature.

### Android failures and fixes

**`tauri.settings.gradle` is missing**

The Gradle wrapper was run before Tauri generated its Android project. Run
`tauri android init --ci`, then start the build with
`tauri android build ...`. Do not manually create this generated script.

**Gradle reports that `.tauri/cli-options-server.json` is missing**

The Gradle wrapper was invoked directly. Tauri's Rust build task needs the
active Tauri CLI process to provide build options. Run the entire build through
`tauri android build`; do not call `./gradlew assembleDebug` as the normal
build path.

**Gradle daemon disappears while installing Android Platform 37**

Install Platform 37 and the other SDK packages before starting the build. If
the first attempt installs them automatically and the daemon exits, verify the
installation completed and rerun the Tauri build. Avoid starting multiple
Gradle builds concurrently.

**Extra flags end up on the Cargo command**

Arguments after `--` are runner arguments and can be forwarded to Cargo by the
Tauri CLI. Do not append Gradle-only flags there. Use Android SDK environment
variables and install required SDK packages before the invocation instead.

**Rust linker/NDK target not found**

Verify `NDK_HOME`, `ANDROID_NDK_HOME`, and `ANDROID_SDK_ROOT`, install
`aarch64-linux-android` with rustup, and rerun `tauri android init --ci` if the
generated project is incomplete.

## Linux desktop release

Build on Linux, using a supported Ubuntu environment. Install Tauri's native
development packages before running Cargo:

```sh
sudo apt-get update
sudo apt-get install --yes \
  build-essential \
  file \
  libayatana-appindicator3-dev \
  libssl-dev \
  libwebkit2gtk-4.1-dev \
  libxdo-dev \
  librsvg2-dev \
  patchelf
```

Build the tested Debian package:

```sh
CARGO_BUILD_JOBS=3 npm run tauri:build -- --bundles deb
```

`CARGO_BUILD_JOBS=3` limits first-build parallelism on constrained runners. If
the runner has more memory and CPU available, omit it or raise the value.

Expected package path:

```text
src-tauri/target/release/bundle/deb/REPLAY_1.0.0_amd64.deb
```

Verify package metadata:

```sh
dpkg-deb --info src-tauri/target/release/bundle/deb/REPLAY_1.0.0_amd64.deb
```

The tested package reports `amd64`, requires `libwebkit2gtk-4.1-0` and
`libgtk-3-0`, and is approximately 11 MB. Tauri can also produce AppImage
bundles with `--bundles appimage`, but validate that bundle independently
before advertising it as a tested artifact.

### Linux failures and fixes

**`gtk+-3.0`, `webkit2gtk-4.1`, or `javascriptcoregtk-4.1` not found**

Install the matching development libraries above. Runtime packages alone are
not enough for Cargo's `pkg-config` checks.

**Cargo native dependency build fails**

Check the first missing `pkg-config` package in the log and install its
development package; verify with `pkg-config --modversion gtk+-3.0
webkit2gtk-4.1 javascriptcoregtk-4.1`. Keep `Cargo.lock` and build on the
native Linux host.

**Vite warns about a large chunk or `__dirname`**

These warnings occurred in the successful build and are not, by themselves,
failures. Continue only when the command exits successfully and the bundle
exists.

## Windows desktop installers

Build on a native Windows x64 runner or workstation with:

- Visual Studio 2022 Build Tools and the **Desktop development with C++**
  workload (MSVC linker and Windows SDK)
- WebView2 runtime / SDK available to Tauri
- The pinned Node, Bun, and Rust versions
- Rust MSVC target (the default on Windows x64)

In PowerShell, install locked dependencies and build both supported Windows
bundle formats:

```powershell
bun install --frozen-lockfile
npm run build
npm run lint
npm run tauri:build -- --bundles msi,nsis
```

Expected output locations:

```text
src-tauri/target/release/bundle/msi/*.msi
src-tauri/target/release/bundle/nsis/*.exe
```

If Visual Studio Build Tools or WebView2 is missing, install the official
Windows prerequisites and retry on Windows. Do not use Linux cross-compilation
as a substitute for validating native Windows installers.

## GitHub release workflow

The app repository may use `.github/workflows/release.yml` to build Windows,
Linux, and macOS desktop bundles on native GitHub-hosted runners and an Android
ARM64 debug APK, then attach artifacts to a GitHub Release for a `v*` tag.
Check that this workflow exists on the app branch before expecting a tag to
publish artifacts; a tag by itself does not build or upload anything.

Before tagging:

1. Commit the lockfiles and toolchain pins.
2. Confirm `npm run build`, `npm run lint`, and the target builds pass.
3. Configure the repository Actions variable `VITE_API_BASE_URL` if the app
   needs a deployed backend.
4. Ensure the workflow's `GITHUB_TOKEN` has `contents: write` for release
   publication and the actor can push the tag.
5. Push a version tag, for example `git tag v1.0.1 && git push origin v1.0.1`.
6. Wait for every matrix job and the publish job; verify assets on the Release
   page rather than treating a pushed tag as proof of publication.

Do not pass a personal access token in chat, logs, command arguments, or
committed files. If a token is exposed, revoke it immediately. Prefer the
repository's scoped GitHub Actions token for the release workflow.

## Final verification checklist

- [ ] Correct repository and branch checked before building
- [ ] `bun install --frozen-lockfile` succeeds
- [ ] `npm run build` succeeds
- [ ] `npm run lint` succeeds
- [ ] Android build runs through the Tauri CLI and outputs a valid ARM64 debug APK
- [ ] Linux build outputs a valid `.deb` on a native Linux host
- [ ] Windows build outputs an installer on a native Windows host
- [ ] Artifact names, sizes, platform and signing status are reported accurately
- [ ] Release page contains the expected uploaded files
- [ ] No signing secrets or private credentials are committed or printed
