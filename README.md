# orbit desktop

orbit tags your git branches (main, release, feature, branch, bug), attaches them to each other in a tree and shows where each one stands against its parent: ready, behind, merged, squash-merged. It rebases them all, parents first, and turns your git tags into release notes. The desktop app shows it in a window, one tab per repository, with notifications and automatic updates.

This repository only holds the app's installers and its update feed (`latest.json`, read by installed apps). This page is rewritten at each release.

## orbit 0.9.3 (beta)

Released 2026-11-29: [release page](https://github.com/Industrieh/orbit-releases/releases/tag/v0.9.3).

| System | Download |
|---|---|
| Linux x64 | [.deb](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.3/orbit_0.9.3_amd64.deb) (Debian, Ubuntu) · [.rpm](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.3/orbit-0.9.3-1.x86_64.rpm) (Fedora, openSUSE) · [AppImage](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.3/orbit_0.9.3_amd64.AppImage) (any distribution) |
| Linux arm64 | [.deb](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.3/orbit_0.9.3_arm64.deb) (Debian, Ubuntu) · [.rpm](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.3/orbit-0.9.3-1.aarch64.rpm) (Fedora, openSUSE) |
| macOS, Apple silicon (M1, M2…) | [.dmg](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.3/orbit_0.9.3_aarch64.dmg) |
| macOS, Intel | [.dmg](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.3/orbit_0.9.3_x64.dmg) |
| Windows x64 | [installer (.exe)](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.3/orbit_0.9.3_x64-setup.exe) · [.msi](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.3/orbit_0.9.3_x64_en-US.msi) |

orbit needs **git**, and your usual access (SSH or HTTPS) to your remotes.

### Release notes

#### What's new

- **Logs, for when something goes wrong.** The app now writes what it and each project do to `orbit.log`. *Settings › Troubleshooting › Show logs* opens its folder.
- **Clicking a notification on macOS opens its project**, as on Linux and Windows. Before, it only brought the app forward.
- **A clearer install page.** The releases repository now opens on how to install orbit on each system. The macOS downloads are named by chip (Apple silicon or Intel).

#### Under the hood

- The macOS app is now signed ad-hoc. It still isn't notarized by Apple: clear it once with `xattr -cr /Applications/orbit.app`, or use *Open Anyway*.
- The desktop app's page has automated tests.

## Install

### Linux

- `.deb`: `sudo apt install ./orbit_0.9.3_amd64.deb`
- `.rpm`: `sudo dnf install ./orbit-0.9.3-1.x86_64.rpm`
- AppImage: `chmod +x orbit_0.9.3_amd64.AppImage`, then run it.

On arm64, take the `arm64` / `aarch64` file instead. On GNOME, the tray icon needs the AppIndicator extension (on by default on Ubuntu).

### macOS

Take the `.dmg` of your Mac's chip ( › *About This Mac* › *Chip*): **Apple silicon** (M1, M2…, `aarch64` in the file name) or **Intel** (`x64`). The Intel one also opens on Apple silicon, through Rosetta, but macOS warns that it won't in a future version.

Open the `.dmg` and drag orbit to Applications. The app isn't notarized by Apple yet, so macOS blocks it at first ("Apple could not verify orbit…"). Before the first launch, run

```sh
xattr -cr /Applications/orbit.app
```

or, after the first blocked launch, allow it in *System Settings › Privacy & Security › Open Anyway*.

### Windows

Run the installer. The app isn't signed yet: if SmartScreen says *Windows protected your PC*, click *More info*, then *Run anyway*.

## Updates

Once installed, orbit looks for a new version at launch and every 6 hours, and tells you with a notification. *Settings › Updates* shows what the new version brings; *Install and restart* installs it (a `.deb` or `.rpm` asks for your password). Updates are signed: the app refuses one that isn't.

## Something wrong?

*Settings › Troubleshooting › Show logs* opens the folder of `orbit.log`, what the app and each project's orbit printed. Send that file with what you did.

| System | Logs |
|---|---|
| Linux | `~/.local/share/com.industrieh.orbit/logs/` |
| macOS | `~/Library/Logs/com.industrieh.orbit/` |
| Windows | `%LOCALAPPDATA%\com.industrieh.orbit\logs\` |
