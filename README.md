# orbit desktop

orbit tags your git branches (main, release, feature, branch, bug), attaches them to each other in a tree and shows where each one stands against its parent: ready, behind, merged, squash-merged. It rebases them all, parents first, and turns your git tags into release notes. The desktop app shows it in a window, one tab per repository, with notifications and automatic updates.

This repository only holds the app's installers and its update feed (`latest.json`, read by installed apps). This page is rewritten at each release.

## orbit 0.9.6 (beta)

Released 2026-12-10: [release page](https://github.com/Industrieh/orbit-releases/releases/tag/v0.9.6).

| System | Download |
|---|---|
| Linux x64 | [.deb](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.6/orbit_0.9.6_amd64.deb) (Debian, Ubuntu) · [.rpm](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.6/orbit-0.9.6-1.x86_64.rpm) (Fedora, openSUSE) · [AppImage](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.6/orbit_0.9.6_amd64.AppImage) (any distribution) |
| Linux arm64 | [.deb](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.6/orbit_0.9.6_arm64.deb) (Debian, Ubuntu) · [.rpm](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.6/orbit-0.9.6-1.aarch64.rpm) (Fedora, openSUSE) |
| macOS, Apple silicon (M1, M2…) | [.dmg](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.6/orbit_0.9.6_aarch64.dmg) |
| macOS, Intel | [.dmg](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.6/orbit_0.9.6_x64.dmg) |
| Windows x64 | [installer (.exe)](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.6/orbit_0.9.6_x64-setup.exe) · [.msi](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.6/orbit_0.9.6_x64_en-US.msi) |

orbit needs **git**, and your usual access (SSH or HTTPS) to your remotes.

### Release notes

#### orbit links

Share a place in orbit with a link:

- **Copy orbit Link** in a branch's or a ticket's menu gives an `orbit://` link to that project, branch or ticket.
- A teammate who opens the link lands on it **in their own clone**: orbit finds the repository by its origin (host, owner and name), whatever folder it lives in. If the project is open, orbit shows its tab or its window; otherwise it finds it among your recent projects.
- Links work on Linux, macOS and Windows.

#### Excel export

- **One sheet per sprint**, plus **Backlog** and **Internal**, next to Tickets and To estimate. Without sprints, everything stays in Tickets.
- Each value is typed in one sheet and shown by formulas in the others, so the workbook stays consistent while you edit it.
- The import reads a value changed **in any sheet**.

#### Tickets page

- The header now has **two rows** that fit any window width. Before, below about 1400 px, Tracking and New ticket ran over the branch column and the page scrolled sideways.
- Cards, Board and Table have their own icons. As the column narrows, Sync and Tracking show only their icon and New ticket reads "New".

## Install

### Linux

- `.deb`: `sudo apt install ./orbit_0.9.6_amd64.deb`
- `.rpm`: `sudo dnf install ./orbit-0.9.6-1.x86_64.rpm`
- AppImage: `chmod +x orbit_0.9.6_amd64.AppImage`, then run it.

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
