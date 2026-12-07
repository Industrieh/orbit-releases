# orbit desktop

orbit tags your git branches (main, release, feature, branch, bug), attaches them to each other in a tree and shows where each one stands against its parent: ready, behind, merged, squash-merged. It rebases them all, parents first, and turns your git tags into release notes. The desktop app shows it in a window, one tab per repository, with notifications and automatic updates.

This repository only holds the app's installers and its update feed (`latest.json`, read by installed apps). This page is rewritten at each release.

## orbit 0.9.4 (beta)

Released 2026-12-07: [release page](https://github.com/Industrieh/orbit-releases/releases/tag/v0.9.4).

| System | Download |
|---|---|
| Linux x64 | [.deb](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.4/orbit_0.9.4_amd64.deb) (Debian, Ubuntu) · [.rpm](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.4/orbit-0.9.4-1.x86_64.rpm) (Fedora, openSUSE) · [AppImage](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.4/orbit_0.9.4_amd64.AppImage) (any distribution) |
| Linux arm64 | [.deb](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.4/orbit_0.9.4_arm64.deb) (Debian, Ubuntu) · [.rpm](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.4/orbit-0.9.4-1.aarch64.rpm) (Fedora, openSUSE) |
| macOS, Apple silicon (M1, M2…) | [.dmg](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.4/orbit_0.9.4_aarch64.dmg) |
| macOS, Intel | [.dmg](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.4/orbit_0.9.4_x64.dmg) |
| Windows x64 | [installer (.exe)](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.4/orbit_0.9.4_x64-setup.exe) · [.msi](https://github.com/Industrieh/orbit-releases/releases/download/v0.9.4/orbit_0.9.4_x64_en-US.msi) |

orbit needs **git**, and your usual access (SSH or HTTPS) to your remotes.

### Release notes

#### What's new

##### Ticket tracking
- **Track your tickets in orbit.** Give each ticket a status, a type, an estimate, a sprint, a due date and fields of your own. Set it up per project in its own settings window: statuses, types and fields, put in order by dragging. Save a setup as a template and share it as a file.
- **A table and a board.** The Tickets page shows the tracked tickets as a table or as a board with one column per status: drag a card to change its status. In the table, tick several rows to change their status, type, sprint or due date at once.
- **Statuses that move on their own.** Automations move a ticket when it is tracked, when its branch moves, and when a Preprod or Prod release ships it. Each stage gets the date of the git tag that shipped it.
- **Since when, and what moved.** Cards and rows show how long a ticket has had its status. A ticket that stays in progress too long needs attention.
- **The Overview page.** See where every ticket stands, and what moved or is new since your last meeting. Copy it as a summary to paste in Teams or a mail, or export it and the tickets as PDF, Excel, CSV or HTML. An exported Excel file can be imported back: tick the columns to apply. You can keep a ticket out of the exports and the summary.

##### The app
- **Instant updates.** The app watches your repositories and refreshes as soon as one changes, without waiting for the next check.
- **A badge on the app's icon** shows how many branches need a rebase, across your projects. It is on the Dock on macOS, the launcher on Linux and the taskbar on Windows. The tray says which project needs what.
- **Act from the notifications.** When branches have new commits to pull or fell behind their parent, the notification offers *Pull* or *Rebase now* (Linux, Windows).
- **Pull requests and the repository, one click away.** A branch's details, its right-click menu and the Branch menu open its pull requests or a new one into its parent, on GitHub, GitLab or Bitbucket. Branches that exist only on origin get the link too. Open the repository in your editor or a terminal (pick which in *Settings › Open in*).
- **View and Branch menus** in the menu bar, and native confirmation dialogs before destructive actions.
- **Open a project by dropping its folder** on the window, from the file manager too. The start view is redone, with a tile per recent project.
- **Drag a ticket out of the app** to paste its link elsewhere (Discord, a mail…).
- **A cleaner look.** Clearer surfaces, more contrast in the light theme, and sharp text in scrolling areas on Linux. The sidebar is lighter, with a *Keyboard shortcuts* button.

##### Changed
- `1` `2` `3` `4` no longer switch pages. They clashed with other parts of the app: use `[` `]` or the header's tabs. Tree or Lanes is now picked in a small switch at the top left of the graph.

#### Under the hood

- An older orbit no longer erases what a newer one wrote in `.orbit-data.json`.

## Install

### Linux

- `.deb`: `sudo apt install ./orbit_0.9.4_amd64.deb`
- `.rpm`: `sudo dnf install ./orbit-0.9.4-1.x86_64.rpm`
- AppImage: `chmod +x orbit_0.9.4_amd64.AppImage`, then run it.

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
