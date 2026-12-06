<div align="center">

# Undead Legacy Mod Launcher

[![Launcher](https://img.shields.io/github/v/release/SM1ThaYe/UndeadLegacyModLauncher?include_prereleases&label=Launcher&color=blue)](https://github.com/SM1ThaYe/UndeadLegacyModLauncher/releases)
[![License](https://img.shields.io/badge/License-Proprietary-red.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20%2864--bit%29-blue.svg)](#requirements)
[![Game](https://img.shields.io/badge/7%20Days%20to%20Die-v2.6%20b14-orange.svg)](https://7daystodie.com/)
[![Mod](https://img.shields.io/badge/Undead%20Legacy-v2.7.40-2ea44f.svg)](https://ul.subquake.com)

An official standalone utility for installing, updating, and playing<br>Subquake's Undead Legacy overhaul mod for 7 Days to Die.

<img width="850" alt="Undead Legacy Mod Launcher - Home" src="ModLauncher_Home.png" />

<details>
<summary>More Screenshots (Backups &amp; Tools / Settings)</summary>
<br>
<img width="820" alt="Undead Legacy Mod Launcher - Backups and Tools" src="ModLauncher_Tools.png" />
<br><br>
<img width="820" alt="Undead Legacy Mod Launcher - Settings" src="ModLauncher_Settings.png" />
</details>

</div>

## Highlights

- **Ultra-Lightweight Native C++ App**: Single `1.56 MB` standalone `.exe` built cleanly with native Windows rendering. Zero Python/Nuitka packer overhead and fast startup.
- **Truly Portable (Zero Clutter)**: Everything runs from the folder containing the `.exe` (storing only `config.json` and `patch_notes_cache.json` beside it). Never writes files to `%APPDATA%`, `%TEMP%`, or the Windows Registry.
- **3-Tab Frosted-Glass Interface**: Crisp dark wasteland UI with adaptive scaling across 1080p, 1440p, 4K, and smaller screens across **Home**, **Backups & Tools**, and **Settings**.
- **Keeps Steam Clean**: Clones your Steam install into a separate folder (`./Subquakes_Undead_Legacy` by default) so your base 7 Days to Die installation stays untouched.
- **Safe Save Games & Snapshot Manager**: Isolates saves and worlds inside `./UserData/`, automatically zips backups before mod updates (keeping the 3 newest snapshots), and includes one-click manual backups and restores.
- **Fast Multi-Part Streaming & Differential Updates**: Resumable TLS 1.2/1.3 downloads with CRC32 file matching so updates only write changed files and safely skip identical ones.
- **Deep File Integrity Scanner**: Verifies game executables, XML files, and Undead Legacy overhaul modules, with one-click repair if anything is missing or corrupted.
- **Official Patch Notes**: Displays grouped changelogs (`ADDED`, `CHANGED`, `FIXED`) fetched via a lightweight single request from `ul.subquake.com/patch-notes`.

## Download

Download the latest build from the **[GitHub Releases page](https://github.com/SM1ThaYe/UndeadLegacyModLauncher/releases)**.

No installer or extraction is needed -- it is a single portable executable (`1.56 MB`). Place the downloaded `.exe` into its own dedicated folder (for example `D:\UndeadLegacyLauncher\Undead Legacy Mod Launcher.exe`) and run it.

> [!IMPORTANT]
> **Windows SmartScreen Warning on First Run:** Because this is free community software without a paid commercial code-signing certificate, Windows may show *"Windows protected your PC"* until the build gathers download reputation. Verify your download against the **SHA-256 checksum** and **VirusTotal scan link** on the Release page, then click **More info -> Run anyway**.

## Requirements

- **Operating System**: Windows 10 or Windows 11 (64-bit) with the standard Microsoft Visual C++ 2015-2022 (x64) runtime *(installed automatically by Steam with 7 Days to Die)*. *(macOS and Linux are not supported.)*
- **Base Game**: A clean install of *7 Days to Die* (`v2.6 b14` Steam Beta branch: in Steam right-click **7 Days to Die -> Properties -> Betas -> v2.6 b14**).
- **Disk Space**:
  - **Launcher only**: ~`2 MB` (`1.56 MB` `.exe` plus tiny settings/cache JSON files beside it).
  - **Fresh standalone install**: **At least `35 GB` free** during setup (~`27 GB` permanent once ~`6.5 GB` of temporary download archives auto-delete, plus room for worlds and rolling save backups).
  - **Updating an existing install (or installing without cloning)**: ~`15 GB` free during download and sync (~`7 GB` mod files permanent).
  - **Installing onto a different drive**: Keep at least `8 GB` free on the launcher `.exe`'s drive for temporary download archives (deleted automatically once sync finishes unless **Keep Downloaded Archives** is turned on).

## Quick Start

1. Place the downloaded `.exe` in a dedicated folder (for example `D:\UndeadLegacyLauncher`).
2. Start `Undead Legacy Mod Launcher.exe` and confirm your Steam *7 Days to Die* folder when prompted on first launch.
3. Click **INSTALL** to clone the base game, download the mod parts, and unpack everything automatically.
4. Once finished, click **PLAY** to launch Undead Legacy.

### Updating Later

- **Updating the Launcher**: Replace your existing `.exe` with the newer `.exe` from Releases. Your `config.json`, installed mod folder, custom modlets, and saves are preserved automatically.
- **Updating the Mod**: The launcher checks for new Undead Legacy releases on startup. When an update appears, click **UPDATE** to back up your saves and sync only changed mod files (your custom modlets and saves stay safe).

## Save Files, Backups & Tools

- **Isolated Saves**: Worlds and player profiles are stored inside `<ModFolder>\UserData\Saves\` by default (`<ModFolder>` is `./Subquakes_Undead_Legacy` next to the launcher unless changed).
- **Automatic & Manual Backups**: Snapshots are saved to `<ModFolder>\UserData\Backups\` with rolling 3-archive retention. You can also create or restore snapshots anytime from **Backups & Tools**.
- **Safe Mod Uninstall**: Using **Uninstall Mod Files** clears modded game files for a clean reinstall while keeping your nested `UserData` saves and backups intact.
- **Note on Game Options**: While the launcher itself never writes to `%APPDATA%` or the Registry, *7 Days to Die* saves its own graphics/audio options and keybinds in the Windows Registry (and uses `%APPDATA%` for saves only if you disable **Isolate Saves & World Data** in Settings).

## Troubleshooting & Important Notes

- **Game takes 30 to 60 seconds to open after clicking PLAY**:
  Undead Legacy loads thousands of custom models and textures into Unity. After clicking **PLAY**, give it up to a minute to reach the main menu.

- **Game crashes with EasyAntiCheat (EAC) error**:
  Undead Legacy uses custom code patches that EAC blocks. Always launch the game via the launcher's **PLAY** button (which passes `-noeac`) rather than starting directly from Steam.

- **Windows SmartScreen popup on first launch**:
  Because this is free community software without a paid commercial code-signing certificate, Windows may show *"Windows protected your PC"* right after a new version is uploaded. Verify the SHA-256 hash listed on the Release page, then click **More info -> Run anyway**.

- **Extraction or file scan feels slow near the end**:
  Windows Search Indexer or real-time antivirus scanning of thousands of new extracted assets can slow disk writes. Installing in a dedicated game folder outside protected system directories keeps everything fast.

- **"Access is Denied" or permission errors**:
  Keep the launcher in a normal folder like `D:\UndeadLegacyLauncher` or `C:\Games\UndeadLegacy`, not inside `C:\Program Files`, `Desktop`, or a OneDrive-synced folder.

- **Steam Overlay not working**:
  Because Undead Legacy runs as a standalone clone outside Steam, Steam Overlay does not attach automatically. You can add the modded folder's `7DaysToDie.exe` as a Non-Steam Game if you want overlay support.

## Log Locations & Bug Reports

If you experience an issue or crash, please include the relevant log files:

- **Game Logs (`Player.log` & `Player-prev.log`)**:
  Press `Win` + `R`, paste:
  `%USERPROFILE%\AppData\LocalLow\The Fun Pimps\7 Days To Die\`
  and press **Enter**.
- **Overhaul / Harmony Logs (if BepInEx is installed)**: `<ModFolder>\BepInEx\LogOutput.log`

Found a launcher bug? Report it on the **[Bug Tracker](https://github.com/SM1ThaYe/UndeadLegacyModLauncher/issues/new/choose)** or ask in the official Undead Legacy Discord.

## About the Code & License

The Undead Legacy Mod Launcher is closed-source freeware, created and maintained by SMiThaYe.

- **Personal Use**: You are welcome to use this launcher freely for personal gaming.
- **Closed Source**: Please do not decompile, reverse engineer, modify, re-host, or redistribute this software on other websites without permission.
- **Disclaimer**: This software is provided "as is" without warranty of any kind.
- **Trademarks**: 7 Days to Die is a registered trademark of The Fun Pimps Entertainment LLC. This is an independent community tool created in collaboration with Subquake.

## Helpful Links

- [Undead Legacy Official Site](https://ul.subquake.com)
- [Official Patch Notes](https://ul.subquake.com/patch-notes)
- [Mod Download](https://ul.subquake.com/download)
- [Launcher Releases](https://github.com/SM1ThaYe/UndeadLegacyModLauncher/releases)

(c) 2026 SMiThaYe & Subquake
