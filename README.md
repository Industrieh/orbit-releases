# orbit desktop

orbit tags your git branches (main, release, feature, branch, bug), attaches them to each other in a tree and shows where each one stands against its parent: ready, behind, merged, squash-merged. It rebases them all, parents first, and turns your git tags into release notes. The desktop app shows it in a window, one tab per repository, with notifications and automatic updates.

This repository only holds the app's installers and its update feed (`latest.json`, read by installed apps). This page is rewritten at each release.

## orbit 0.9.5 (beta)

Released 2026-12-08: [release page](https://github.com/Industrieh/orbit-releases/releases/tag/v0.9.5).

| System | Download |
|---|---|
| Linux x64 | [.deb](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.5/orbit_0.9.5_amd64.deb) (Debian, Ubuntu) · [.rpm](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.5/orbit-0.9.5-1.x86_64.rpm) (Fedora, openSUSE) · [AppImage](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.5/orbit_0.9.5_amd64.AppImage) (any distribution) |
| Linux arm64 | [.deb](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.5/orbit_0.9.5_arm64.deb) (Debian, Ubuntu) · [.rpm](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.5/orbit-0.9.5-1.aarch64.rpm) (Fedora, openSUSE) |
| macOS, Apple silicon (M1, M2…) | [.dmg](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.5/orbit_0.9.5_aarch64.dmg) |
| macOS, Intel | [.dmg](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.5/orbit_0.9.5_x64.dmg) |
| Windows x64 | [installer (.exe)](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.5/orbit_0.9.5_x64-setup.exe) · [.msi](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.5/orbit_0.9.5_x64_en-US.msi) |

orbit needs **git**, and your usual access (SSH or HTTPS) to your remotes.

### Release notes

#### Jira sync

orbit can now read your tickets from Jira (Cloud or Server / Data Center). It only reads: nothing is ever written to Jira.

- **Connect a Jira site** in Settings › Tracking › Sources: its address, your e-mail (Cloud) and a token. The token is tested, then kept in your system's keychain, never in a file, and never shown again.
- **Choose what to follow**: the tickets linked to your branches, plus a JQL query you can test.
- **Map the fields**: which Jira field fills each orbit field, and what each Jira status and issue type means here. orbit guesses everything from the site, so you only fix what is wrong.
- **Sync**: orbit reads Jira when the project opens and tells you if something changed (Review / Later), or on demand with **Sync** (Overview, Tickets). The sync window shows each difference. Pick what to take and which new tickets to add, then apply it as one change, undone with a single Undo. A difference you leave unticked stays quiet until Jira changes it again.
- **Assignee**: a new Assignee field. You'll find it on cards and the board, as a column of the table (with a filter and Group by assignee), in the exports and the Excel import, and in the summary. A synced ticket says where it came from: "From Jira · synced 10 min ago".

#### A cleaner, more consistent interface

- **Simpler header**: search, Rebase, Push, Pull and Undo / Redo stay. Keyboard shortcuts and the connection's state move to a **⋯** menu. **Hide merged** now sits next to Tree / Lanes over the graph, and reads "Merged hidden" while on.
- **One set of icons** drawn the same everywhere, instead of text symbols that looked different from one font to another.
- **Buttons, counts and dialogs** now look and behave the same on every page.
- **Keyboard focus**: one clear focus ring when you use Tab. Dialogs, the ticket drawer, the calendar and menus take the focus, keep Tab inside, close with Escape (even from a field) and give the focus back when they close.
- **Desktop conventions**: text no longer gets selected when you drag across the app (fields and copyable text still can be); clickable things keep the hand cursor; the browser's right-click menu is gone.
- **Launch at login** is now asked at the first launch, instead of being turned on without asking.

#### Faster and more reliable

- **About half the git work** for each refresh, so big repositories load and refresh faster.
- **Lighter file watching**: orbit no longer leaks system resources while it watches your repositories, and it slows down for projects you aren't looking at.
- **No more hangs**: a git command that hangs (a dead network, a hook) is stopped after a while, git never asks for a password in the background, and a call to orbit's core that never answers fails instead of waiting forever.
- **Clean quit and updates**: orbit lets its core finish before quitting or installing an update.
- **Tabs are isolated**: a problem in one project's tab no longer affects the others, and each tab keeps its own dialogs and focus.
- **Emoji**: a branch name or commit message with an emoji can no longer break the connection between the app and its core.

#### Windows

Windows is now fully supported, and checked on Windows at every change:

- *Move Tab to New Window* and *Tracking* no longer freeze the app.
- *Tracking* now opens on Windows (it never did), and from a subfolder of a repository on every system.
- `[` and `]` typed with AltGr (on a French keyboard, for example) switch tabs, like Option symbols on a Mac.
- Your home folder shows as `~`.

#### Fixes

- Pressing `[` or `]` quickly (or holding the key) no longer skips a tab change.
- Tab moves between the buttons of the Rebase, Push and Clean up dialogs again.

## Install

### Linux

- `.deb`: `sudo apt install ./orbit_0.9.5_amd64.deb`
- `.rpm`: `sudo dnf install ./orbit-0.9.5-1.x86_64.rpm`
- AppImage: `chmod +x orbit_0.9.5_amd64.AppImage`, then run it.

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
