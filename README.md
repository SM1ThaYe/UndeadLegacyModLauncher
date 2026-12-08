<div align="center">

# Undead Legacy Mod Launcher

[![Launcher](https://img.shields.io/github/v/release/SM1ThaYe/UndeadLegacyModLauncher?include_prereleases&label=Launcher&color=blue)](https://github.com/SM1ThaYe/UndeadLegacyModLauncher/releases)
[![License](https://img.shields.io/badge/License-Proprietary-red.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20%2864--bit%29-blue.svg)](#requirements)
[![Game](https://img.shields.io/badge/7%20Days%20to%20Die-v2.6%20b14-orange.svg)](https://7daystodie.com/)
[![Mod](https://img.shields.io/badge/Undead%20Legacy-v2.7.40-2ea44f.svg)](https://ul.subquake.com)

A standalone desktop tool for installing, updating, and playing<br>Subquake's Undead Legacy overhaul mod for 7 Days to Die.

<img width="850" alt="Undead Legacy Mod Launcher Home tab" src="ModLauncher_Home.png" />

<details>
<summary>More Screenshots (Backups &amp; Tools / Settings)</summary>
<br>
<img width="820" alt="Undead Legacy Mod Launcher Backups and Tools tab" src="ModLauncher_Tools.png" />
<br><br>
<img width="820" alt="Undead Legacy Mod Launcher Settings tab" src="ModLauncher_Settings.png" />
</details>

</div>

## Main Features

- **Small Native Windows App:** Single `1.61 MB` standalone `.exe` written in C++ with native Windows rendering, so it starts quickly with no Python or packer overhead.
- **Portable Setup:** Everything runs from the folder containing the `.exe`, keeping only `config.json` and `patch_notes_cache.json` beside it. Nothing is written to `%APPDATA%`, `%TEMP%`, or the Windows Registry.
- **3-Tab Interface:** Clean layout across **Home**, **Backups & Tools**, and **Settings** with automatic scaling for 1080p, 1440p, 4K, and smaller laptop screens.
- **Keeps Steam Clean:** Copies your Steam install into a separate folder (`./Subquakes_Undead_Legacy` by default) so your base 7 Days to Die game stays untouched.
- **Save Isolation and Backups:** Keeps saves and worlds inside `./UserData/`, backs up your saves automatically before mod updates (keeping the 3 newest snapshots), and lets you create or restore backups in one click.
- **Resumable Downloads and File Sync:** Downloads mod archives over TLS 1.2/1.3 and checks CRC32 hashes so updates only write changed files and skip identical ones.
- **File Integrity Scanner:** Checks game executables, XML files, and Undead Legacy modules, and can repair missing or damaged files through differential sync.
- **Official Patch Notes:** Shows grouped changelogs (`ADDED`, `CHANGED`, `FIXED`) fetched via a single request from `ul.subquake.com/patch-notes`.

## Download

Grab the latest build from the **[GitHub Releases page](https://github.com/SM1ThaYe/UndeadLegacyModLauncher/releases)**.

No installer or extraction is needed. It is a single portable executable (`1.61 MB`). Put the downloaded `.exe` into its own folder (for example `D:\UndeadLegacyLauncher\Undead Legacy Mod Launcher.exe`) and run it.

> [!IMPORTANT]
> **Windows SmartScreen Warning on First Run:** Because this is free community software without a paid commercial code-signing certificate, Windows may show *"Windows protected your PC"* until the build gathers download reputation. Check the **SHA-256 hash** and **VirusTotal scan link** on the Release page, then click **More info -> Run anyway**.

## Requirements

- **Operating System:** Windows 10 or Windows 11 (64-bit) with the standard Microsoft Visual C++ 2015-2022 (x64) runtime *(installed automatically by Steam with 7 Days to Die)*. *(macOS and Linux are not supported.)*
- **Base Game:** A clean install of *7 Days to Die* (`v2.6 b14` Steam Beta branch: in Steam right-click **7 Days to Die -> Properties -> Betas -> v2.6 b14**).
- **Disk Space:**
  - **Launcher only:** Around `2 MB` (`1.61 MB` `.exe` plus tiny settings/cache JSON files beside it).
  - **Fresh standalone install:** At least `35 GB` free during setup (around `27 GB` permanent once temporary archives auto-delete, plus room for worlds and save backups).
  - **Updating an existing install (or installing without cloning):** Around `15 GB` free during download and sync (around `7 GB` permanent).
  - **Installing onto a different drive:** Keep at least `8 GB` free on the launcher `.exe` drive for temporary download archives (or `16 GB` if using split binary archive parts).

## Quick Start

1. Put the downloaded `.exe` in its own folder (for example `D:\UndeadLegacyLauncher`).
2. Start `Undead Legacy Mod Launcher.exe` and confirm your Steam *7 Days to Die* folder when First-Time Setup appears.
3. Click **INSTALL** to clone the base game, download the mod parts, and unpack everything.
4. Once finished, click **PLAY** to launch Undead Legacy.

### Updating Later

- **Updating the Launcher:** Replace your existing `.exe` with the newer `.exe` from Releases. Your `config.json`, installed mod folder, custom modlets, and saves stay intact.
- **Updating the Mod:** The launcher checks for new Undead Legacy releases on startup. When an update appears, click **UPDATE** to back up your saves and sync only changed mod files.

## Save Files, Backups & Tools

- **Isolated Saves:** Worlds and player profiles are stored inside `<ModFolder>\UserData\Saves\` by default (`<ModFolder>` is `./Subquakes_Undead_Legacy` next to the launcher unless changed).
- **Automatic and Manual Backups:** Snapshots are saved to `<ModFolder>\UserData\Backups\` with rolling 3-archive retention. You can also create or restore snapshots anytime from **Backups & Tools**.
- **Safe Mod Uninstall:** Using **Uninstall Mod Files** clears modded game files for a clean reinstall while keeping your nested `UserData` saves and backups safe.
- **Game Options Note:** While the launcher never writes to `%APPDATA%` or the Registry, *7 Days to Die* saves its own graphics, audio, and keybind settings in the Windows Registry (and uses `%APPDATA%` for saves only if you turn off **Isolate Saves & World Data** in Settings).

## Troubleshooting & Notes

- **Game takes 30 to 60 seconds to open after clicking PLAY:**
  Undead Legacy loads thousands of custom models and textures into Unity. After clicking **PLAY**, give it up to a minute to reach the main menu.

- **Game crashes with EasyAntiCheat (EAC) error:**
  Undead Legacy uses custom code patches that EAC blocks. Always launch the game using the launcher's **PLAY** button (which passes `-noeac`) rather than starting directly from Steam.

- **Windows SmartScreen popup on first launch:**
  Because this is free community software without a paid commercial certificate, Windows may show *"Windows protected your PC"* right after a new build goes live. Check the SHA-256 hash on the Release page, then click **More info -> Run anyway**.

- **Extraction or file scan feels slow near the end:**
  Windows Search Indexer or real-time antivirus scanning of extracted assets can slow disk writes. Installing in a dedicated game folder outside protected system folders keeps things faster.

- **"Access is Denied" or permission errors:**
  Keep the launcher in a normal folder like `D:\UndeadLegacyLauncher` or `C:\Games\UndeadLegacy`, not inside `C:\Program Files`, `Desktop`, or a OneDrive-synced folder.

- **Steam Overlay not working:**
  Because Undead Legacy runs from a standalone folder outside Steam, Steam Overlay does not attach automatically. You can add the modded folder's `7DaysToDie.exe` as a Non-Steam Game if you want overlay support.

## Log Locations & Bug Reports

If you hit an issue or crash, include the relevant log files:

- **Game Logs (`Player.log` & `Player-prev.log`):**
  Press `Win` + `R`, paste:
  `%USERPROFILE%\AppData\LocalLow\The Fun Pimps\7 Days To Die\`
  and press **Enter**.
- **Overhaul / Harmony Logs (if BepInEx is installed):** `<ModFolder>\BepInEx\LogOutput.log`

Found a launcher bug? Report it on the **[Bug Tracker](https://github.com/SM1ThaYe/UndeadLegacyModLauncher/issues/new/choose)** or ask in the official Undead Legacy Discord.

## About the Code & License

The Undead Legacy Mod Launcher is closed-source freeware, created and maintained by SMiThaYe.

- **Personal Use:** You are welcome to use this launcher freely for personal gaming.
- **Closed Source:** Please do not decompile, reverse engineer, modify, re-host, or redistribute this software on other websites without permission.
- **Disclaimer:** This software is provided "as is" without warranty of any kind.
- **Trademarks:** 7 Days to Die is a registered trademark of The Fun Pimps Entertainment LLC. This is an independent community tool created in collaboration with Subquake.

## Helpful Links

- [Undead Legacy Official Site](https://ul.subquake.com)
- [Official Patch Notes](https://ul.subquake.com/patch-notes)
- [Mod Download](https://ul.subquake.com/download)
- [Launcher Releases](https://github.com/SM1ThaYe/UndeadLegacyModLauncher/releases)

(c) 2026 SMiThaYe & Subquake
