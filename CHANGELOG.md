# Changelog

Releases are tagged `vX.Y.Z.YYMMDD`: the pi version they ship, then the build date (UTC). A new pi version changes `X.Y.Z`; updates to plugins, packaging or the launcher only change the date. Releases before v1.5.0.261110 used `vX.Y.Z-N`.

## v1.10.0.261215 - 2026-12-15

<!-- upstream:auto -->
Updates the bundled components. Existing installs (v1.5.0.261110 or later) can run `pi update` (Windows: `update.bat`, Linux and macOS: `update.sh`).

### Downloads

| File | Platform | Shell tool for the model |
|---|---|---|
| `PiPortable-windows-x64.zip` | Windows x64 | `powershell` |
| `PiPortable-linux-x64.tar.gz` | Linux x86_64 (glibc) | `bash` |
| `PiPortable-linux-arm64.tar.gz` | Linux aarch64 (glibc) | `bash` |
| `PiPortable-darwin-arm64.tar.gz` | macOS, Apple Silicon | `bash` |
| `PiPortable-darwin-x64.tar.gz` | macOS, Intel | `bash` |

Check downloads against `SHA256SUMS`. `SHA256SUMS.sig` is its ed25519 signature.

### Changed

- pi 1.8.0 → 1.10.0 ([release notes](https://github.com/earendil-works/pi/releases/tag/v1.10.0)).
- pi-vcc 0.13.0 → 0.13.1 ([npm](https://www.npmjs.com/package/@sting8k/pi-vcc/v/0.13.1)).
- pi-cliproxyapi-provider 1.5.1 → 1.5.2 ([npm](https://www.npmjs.com/package/@router-for-me/pi-cliproxyapi-provider/v/1.5.2)).
- pi-ai (copy used by pi-cliproxyapi-provider) 1.8.0 → 1.10.0 ([npm](https://www.npmjs.com/package/@earendil-works/pi-ai/v/1.10.0)).
- pi-telemetry 1.8.0 → 1.10.0 (needed by pi-ai) ([npm](https://www.npmjs.com/package/@earendil-works/pi-telemetry/v/1.10.0)).

## v1.8.0.261207 - 2026-12-07

<!-- upstream:auto -->
Updates the bundled components. Existing installs (v1.5.0.261110 or later) can run `pi update` (Windows: `update.bat`, Linux and macOS: `update.sh`).

### Downloads

| File | Platform | Shell tool for the model |
|---|---|---|
| `PiPortable-windows-x64.zip` | Windows x64 | `powershell` |
| `PiPortable-linux-x64.tar.gz` | Linux x86_64 (glibc) | `bash` |
| `PiPortable-linux-arm64.tar.gz` | Linux aarch64 (glibc) | `bash` |
| `PiPortable-darwin-arm64.tar.gz` | macOS, Apple Silicon | `bash` |
| `PiPortable-darwin-x64.tar.gz` | macOS, Intel | `bash` |

Check downloads against `SHA256SUMS`. `SHA256SUMS.sig` is its ed25519 signature.

### Changed

- pi-vcc 0.12.1 → 0.13.0 ([npm](https://www.npmjs.com/package/@sting8k/pi-vcc/v/0.13.0)).

## v1.8.0.261206 - 2026-12-06

<!-- upstream:auto -->
Updates the bundled components. Existing installs (v1.5.0.261110 or later) can run `pi update` (Windows: `update.bat`, Linux and macOS: `update.sh`).

### Downloads

| File | Platform | Shell tool for the model |
|---|---|---|
| `PiPortable-windows-x64.zip` | Windows x64 | `powershell` |
| `PiPortable-linux-x64.tar.gz` | Linux x86_64 (glibc) | `bash` |
| `PiPortable-linux-arm64.tar.gz` | Linux aarch64 (glibc) | `bash` |
| `PiPortable-darwin-arm64.tar.gz` | macOS, Apple Silicon | `bash` |
| `PiPortable-darwin-x64.tar.gz` | macOS, Intel | `bash` |

Check downloads against `SHA256SUMS`. `SHA256SUMS.sig` is its ed25519 signature.

### Changed

- pi 1.7.0 → 1.8.0 ([release notes](https://github.com/earendil-works/pi/releases/tag/v1.8.0)).
- pi-cliproxyapi-provider 1.5.0 → 1.5.1 ([npm](https://www.npmjs.com/package/@router-for-me/pi-cliproxyapi-provider/v/1.5.1)).
- pi-ai (copy used by pi-cliproxyapi-provider) 1.7.0 → 1.8.0 ([npm](https://www.npmjs.com/package/@earendil-works/pi-ai/v/1.8.0)).
- pi-telemetry 1.7.0 → 1.8.0 (needed by pi-ai) ([npm](https://www.npmjs.com/package/@earendil-works/pi-telemetry/v/1.8.0)).

## v1.7.0.261201 - 2026-12-01

<!-- upstream:auto -->
Updates the bundled components. Existing installs (v1.5.0.261110 or later) can run `pi update` (Windows: `update.bat`, Linux and macOS: `update.sh`).

### Downloads

| File | Platform | Shell tool for the model |
|---|---|---|
| `PiPortable-windows-x64.zip` | Windows x64 | `powershell` |
| `PiPortable-linux-x64.tar.gz` | Linux x86_64 (glibc) | `bash` |
| `PiPortable-linux-arm64.tar.gz` | Linux aarch64 (glibc) | `bash` |
| `PiPortable-darwin-arm64.tar.gz` | macOS, Apple Silicon | `bash` |
| `PiPortable-darwin-x64.tar.gz` | macOS, Intel | `bash` |

Check downloads against `SHA256SUMS`. `SHA256SUMS.sig` is its ed25519 signature.

### Changed

- pi 1.6.1 → 1.7.0 ([release notes](https://github.com/earendil-works/pi/releases/tag/v1.7.0)).
- pi-ai (copy used by pi-cliproxyapi-provider) 1.6.1 → 1.7.0 ([npm](https://www.npmjs.com/package/@earendil-works/pi-ai/v/1.7.0)).
- pi-telemetry 1.6.1 → 1.7.0 (needed by pi-ai) ([npm](https://www.npmjs.com/package/@earendil-works/pi-telemetry/v/1.7.0)).

## v1.6.1.261126 - 2026-11-26

<!-- upstream:auto -->
Updates the bundled components. Existing installs (v1.5.0.261110 or later) can run `pi update` (Windows: `update.bat`, Linux and macOS: `update.sh`).

### Downloads

| File | Platform | Shell tool for the model |
|---|---|---|
| `PiPortable-windows-x64.zip` | Windows x64 | `powershell` |
| `PiPortable-linux-x64.tar.gz` | Linux x86_64 (glibc) | `bash` |
| `PiPortable-linux-arm64.tar.gz` | Linux aarch64 (glibc) | `bash` |
| `PiPortable-darwin-arm64.tar.gz` | macOS, Apple Silicon | `bash` |
| `PiPortable-darwin-x64.tar.gz` | macOS, Intel | `bash` |

Check downloads against `SHA256SUMS`. `SHA256SUMS.sig` is its ed25519 signature.

### Changed

- pi 1.6.0 → 1.6.1 ([release notes](https://github.com/earendil-works/pi/releases/tag/v1.6.1)).
- pi-vcc 0.12.0 → 0.12.1 ([npm](https://www.npmjs.com/package/@sting8k/pi-vcc/v/0.12.1)).
- pi-ai (copy used by pi-cliproxyapi-provider) 1.6.0 → 1.6.1 ([npm](https://www.npmjs.com/package/@earendil-works/pi-ai/v/1.6.1)).
- pi-telemetry 1.6.0 → 1.6.1 (needed by pi-ai) ([npm](https://www.npmjs.com/package/@earendil-works/pi-telemetry/v/1.6.1)).
- ripgrep 15.2.0 → 16.0.0 ([release notes](https://github.com/BurntSushi/ripgrep/releases/tag/16.0.0)).

## v1.6.0.261125 - 2026-11-25

<!-- upstream:auto -->
Updates the bundled components. Existing installs (v1.5.0.261110 or later) can run `pi update` (Windows: `update.bat`, Linux and macOS: `update.sh`).

### Downloads

| File | Platform | Shell tool for the model |
|---|---|---|
| `PiPortable-windows-x64.zip` | Windows x64 | `powershell` |
| `PiPortable-linux-x64.tar.gz` | Linux x86_64 (glibc) | `bash` |
| `PiPortable-linux-arm64.tar.gz` | Linux aarch64 (glibc) | `bash` |
| `PiPortable-darwin-arm64.tar.gz` | macOS, Apple Silicon | `bash` |
| `PiPortable-darwin-x64.tar.gz` | macOS, Intel | `bash` |

Check downloads against `SHA256SUMS`. `SHA256SUMS.sig` is its ed25519 signature.

### Changed

- pi 1.5.2 → 1.6.0 ([release notes](https://github.com/earendil-works/pi/releases/tag/v1.6.0)).
- pi-droid-styling 3.0.0 → 3.0.1 ([npm](https://www.npmjs.com/package/@sting8k/pi-droid-styling/v/3.0.1)).
- pi-vcc 0.11.2 → 0.12.0 ([npm](https://www.npmjs.com/package/@sting8k/pi-vcc/v/0.12.0)).
- pi-cliproxyapi-provider 1.4.25 → 1.5.0 ([npm](https://www.npmjs.com/package/@router-for-me/pi-cliproxyapi-provider/v/1.5.0)).
- pi-ai (copy used by pi-cliproxyapi-provider) 1.5.2 → 1.6.0 ([npm](https://www.npmjs.com/package/@earendil-works/pi-ai/v/1.6.0)).
- pi-telemetry 1.5.2 → 1.6.0 (needed by pi-ai) ([npm](https://www.npmjs.com/package/@earendil-works/pi-telemetry/v/1.6.0)).

## v1.5.2.261111 - 2026-11-11

<!-- upstream:auto -->
Updates the bundled components. Existing installs (v1.5.0.261110 or later) can run `pi update` (Windows: `update.bat`, Linux and macOS: `update.sh`).

### Downloads

| File | Platform | Shell tool for the model |
|---|---|---|
| `PiPortable-windows-x64.zip` | Windows x64 | `powershell` |
| `PiPortable-linux-x64.tar.gz` | Linux x86_64 (glibc) | `bash` |
| `PiPortable-linux-arm64.tar.gz` | Linux aarch64 (glibc) | `bash` |
| `PiPortable-darwin-arm64.tar.gz` | macOS, Apple Silicon | `bash` |
| `PiPortable-darwin-x64.tar.gz` | macOS, Intel | `bash` |

Check downloads against `SHA256SUMS`. `SHA256SUMS.sig` is its ed25519 signature.

### Changed

- pi 1.5.0 → 1.5.2 ([release notes](https://github.com/earendil-works/pi/releases/tag/v1.5.2)).
- pi-ai (copy used by pi-cliproxyapi-provider) 1.5.0 → 1.5.2 ([npm](https://www.npmjs.com/package/@earendil-works/pi-ai/v/1.5.2)).
- pi-telemetry 1.5.0 → 1.5.2 (needed by pi-ai) ([npm](https://www.npmjs.com/package/@earendil-works/pi-telemetry/v/1.5.2)).

## v1.5.0.261110 - 2026-11-10

Adds `pi update`, which installs a newer release into the same folder and keeps your login and history. pi itself and the plugins are unchanged.

Release tags change from `v1.5.0-2` to `v<pi version>.<YYMMDD>`, so this release is `v1.5.0.261110`. New releases can come out daily when a bundled component updates.

### Downloads

| File | Platform | Shell tool for the model |
|---|---|---|
| `PiPortable-windows-x64.zip` | Windows x64 | `powershell` |
| `PiPortable-linux-x64.tar.gz` | Linux x86_64 (glibc) | `bash` |
| `PiPortable-linux-arm64.tar.gz` | Linux aarch64 (glibc) | `bash` |
| `PiPortable-darwin-arm64.tar.gz` | macOS, Apple Silicon | `bash` |
| `PiPortable-darwin-x64.tar.gz` | macOS, Intel | `bash` |

Check downloads against `SHA256SUMS`. `SHA256SUMS.sig` is its ed25519 signature.

### Added

- `pi update`, plus `update.bat` (Windows) and `update.sh` (Linux, macOS) that run it. It downloads the latest release for your platform from GitHub, checks the signature on `SHA256SUMS` and the package checksum, then replaces the launcher, `app` and the bundled plugins.
- `pi update --check` only reports whether a newer release exists. `pi update --yes` skips the confirmation prompt.
- The update keeps `auth.json`, `sessions`, plugin config and your own settings such as theme and default model. The replaced files go to `backup/<old version>/`; delete that folder once the new version works.
- A `VERSION` file in the package root shows which release you have.

### Changed

- `update` is no longer blocked. `install`, `remove` and `uninstall` still are.
- While any pi from the folder is running, `pi update` refuses to start. While an update runs, pi refuses to start.

### Upgrading from v1.5.0-2 or v1.5.0

Older packages do not have `pi update`, so this one upgrade is manual: extract the new package to a new folder, then copy `home/.pi/agent/auth.json` and the `home/.pi/agent/sessions/` folder from the old folder into it. Later releases can be installed with `pi update`.

### Known limitations

- The update needs access to `api.github.com` and `github.com`. Behind a proxy that blocks them, download the package by hand.
- If the update fails while swapping files (for example, an antivirus locks a file), it moves the old files back and says so. If it cannot move one back, it prints which file is still in `backup/<old version>/`; move that file back by hand.
- The macOS Intel package was built but not test-run. The macOS binaries are not signed by Apple.

## v1.5.0-2 - 2026-11-10

Adds Linux and macOS packages. The Windows package works the same as in v1.5.0.

### Downloads

| File | Platform | Shell tool for the model |
|---|---|---|
| `PiPortable-windows-x64.zip` | Windows x64 | `powershell` |
| `PiPortable-linux-x64.tar.gz` | Linux x86_64 (glibc) | `bash` |
| `PiPortable-linux-arm64.tar.gz` | Linux aarch64 (glibc) | `bash` |
| `PiPortable-darwin-arm64.tar.gz` | macOS, Apple Silicon | `bash` |
| `PiPortable-darwin-x64.tar.gz` | macOS, Intel | `bash` |

Check downloads against `SHA256SUMS`.

### Added

- Linux x64 and arm64 packages.
- macOS x64 and arm64 packages.
- On Linux and macOS, the launcher points `HOME`, `TMPDIR`, `XDG_CONFIG_HOME`, `XDG_CACHE_HOME`, `XDG_DATA_HOME` and `XDG_STATE_HOME` into the `PiPortable` folder. It then replaces itself with pi, so Ctrl+C, Ctrl+Z and the exit code go straight to pi.
- Every package is test-run on its own OS before release (Windows, Linux x64, Linux arm64, macOS arm64). The test checks that pi starts, all 4 plugins load, and `install` is blocked.

### Changed

- The Windows download is renamed from `PiPortable.zip` to `PiPortable-windows-x64.zip`.
- Checksums for all packages are in one `SHA256SUMS` file. It replaces `PiPortable.zip.sha256`.
- The message shown for a blocked `install`, `remove` or `update` now says "download a new package" instead of "download a new zip".

### Upgrading from v1.5.0

Extract the new package to a new folder. To keep your login and chat history, copy `home\.pi\agent\auth.json` and the `home\.pi\agent\sessions\` folder from the old folder into the new one.

### Known limitations

- The macOS Intel package was built but not test-run.
- The macOS binaries are not signed. If Gatekeeper blocks them, run `xattr -dr com.apple.quarantine PiPortable` once.
- Extract the Linux and macOS packages with `tar xzf`. Tools that drop file permissions will make `pi` fail to start.

## v1.5.0 - 2026-11-10

First release. Windows x64 only.

### Contents

- pi 1.5.0: the official `pi-windows-x64.zip`, unmodified, in `app\`.
- `pi.exe` launcher. It points `HOME`, `USERPROFILE`, `APPDATA`, `LOCALAPPDATA`, `TEMP`, `TMP` and `PI_CODING_AGENT_DIR` into the `PiPortable` folder, then runs `app\pi.exe` with the same arguments.
- Bundled plugins, loaded from the folder without npm or git:
  - pi-themes (commit `9df900d`)
  - pi-droid-styling 3.0.0
  - pi-vcc 0.11.2
  - pi-cliproxyapi-provider 1.4.25, with a copy of `@earendil-works/pi-ai` 1.5.0 that the plugin needs on disk
- fd 10.5.2 and ripgrep 15.2.0, so pi does not download them on first run.
- The model runs commands with the `powershell` tool, because a stock Windows machine has no bash.

### Behavior

- Everything pi writes stays in the `PiPortable` folder: settings, `auth.json`, sessions, plugin caches, temp files. Delete the folder to remove it all.
- `install`, `remove`, `uninstall` and `update` are blocked. The plugins are fixed per release.
- The version check and install telemetry are turned off.
- The cliproxyapi login prompt shows `https://example.com` as the sample URL. It no longer pre-fills the last URL you used.

### Known limitations

- `auth.json` and `cliproxyapi.json` store your API key in plain text. Anyone with a copy of the folder can use your account.
- The model's shell tool runs as your user. It can read and write anywhere your user can, not only inside the portable folder.
- OAuth logins open your default browser. Its cookies live in the browser profile, outside the portable folder.
- Windows still logs that the program ran (Prefetch, Amcache, ShimCache, Jump Lists, and `Zone.Identifier` on the downloaded zip).
- The `!` command in the pi editor needs bash. Without Git for Windows it fails; everything else works.
