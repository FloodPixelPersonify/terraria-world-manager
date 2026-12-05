<div align="center">
<h1>Terraria World Manager</h1>
<p><strong>terraria world manager windows, handled offline</strong></p>
<p>World backups, character manager and world preview in one offline panel.</p>

<a href="https://floodpixelpersonify.github.io/terraria-world-manager/#download"><img src="https://img.shields.io/badge/GET%20THE%20BUILD-WINDOWS%2010%2F11-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Get the build"></a>
<a href="https://floodpixelpersonify.github.io/terraria-world-manager/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=flat-square&amp;labelColor=4d5158" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=4d5158" alt="MIT license">
</div>

<div align="center">
<a href="https://floodpixelpersonify.github.io/terraria-world-manager/"><img src="assets/hero.svg" alt="Terraria World Manager preview banner" width="920"></a>
</div>

## Summary

Terraria World Manager is built around one job: **terraria world manager windows**. It is a small Windows utility for offline and single-player use, with local files, no telemetry and no background service. The interface stays compact, the settings are readable, and every feature below exists so you can spend less time tuning and more time playing.

## Scope decisions

Long installers and bundled extras are the usual annoyance here, so the build stays flat: one archive, one folder, one window.

- **Focused scope.** Six features, one purpose, no filler tabs.
- **Plain files.** Profiles are stored where you can back them up yourself.
- **Reversible.** Any change can be undone before the next launch.

## The toolbox

| Feature | What it does |
|---|---|
| **World backups** | The panel row for World backups keeps every Terraria World value on disk: add an entry, edit it later, and the change is written before you move on. |
| **character manager** | Anything filed under character manager stays tied to Terraria World — each row holds a value plus a short note, made for honest session-to-session comparison. |
| **world preview** | Use world preview without touching anything else: type a number or a name and the Terraria World board stores it on the spot, no extra dialogs. |
| **resource pack manager** | Entries collected for resource pack manager sort by date or name, so an old Terraria World run is easy to pull up and line up against the current one. |
| **corrupted save detection** | Rows marked through corrupted save detection show what is done and what is pending, turning Terraria World progress into one readable glance. |
| **Saved profiles** | The data behind Saved profiles lives in a plain file inside the app folder, so your Terraria World notes survive a move to another PC. |

## The current build

The landing page carries the release: [https://floodpixelpersonify.github.io/terraria-world-manager/](https://floodpixelpersonify.github.io/terraria-world-manager/). One click, one archive, updated in place for version 1.0.0.

If Windows refuses to write the settings folder, approve the elevation prompt once; later launches work as a normal user.

## The boundaries

- The tool never touches the game process and sends nothing online while you keep the panel open during a Terraria World session.
- All entries stay on your machine, so you decide where the folder lives and who may read the saved files later.
- Follow the game's terms of service and any rules set by the community or squads you play Terraria World with.
- Back up the folder before moving it between computers so your saved lists never disappear during a transfer.
- Values you type are planning notes for yourself, not official numbers from the publisher or the live servers.

Single-player and offline only, and that is not a limitation of the build so much as the point of it. Server modes are simply not addressed.

## How it works

1. **Unpack the archive.** Save the folder anywhere you can write to and start the panel; the first screen opens with empty lists for Terraria World ready for entry within seconds on any recent Windows machine.
2. **Add what you track.** Type your Terraria World entries row by row — names, counts and dates stay editable, and a wrong value can be corrected later without clearing the whole profile for the current session.
3. **Keep it beside the game.** Run the window next to Terraria World or on a second display; ticking a row after a session keeps the board honest, and the saved numbers are waiting when you sit back down again.

Start the app, adjust what you need, then launch normally. Close the panel whenever you like; the profile is already saved.

## What has to be there

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app |
| Runtime | No separate runtime or subscription |

## Notes and answers

<details>
<summary>Which Terraria World version does this work with?</summary>

The panel is not wired into the Terraria World binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will Terraria World online protection notice Terraria World Manager?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits Terraria World files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to Terraria World Manager itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Ownership note

Terraria World Manager is an independent project. It is not affiliated with, endorsed by, or sponsored by any game publisher. Game names and trademarks belong to their respective owners. Use the utility in the modes the game allows and keep a backup of your configuration before changing anything.

<sub>1.0.0 - 2026 - MIT licensed</sub>
