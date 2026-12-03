<div align="center">

# 📚 Kotatsu Desktop

**Native high-speed manga, manhwa & webtoon reader for Windows and Linux**  
*Desktop companion with full sync compatibility with the [Kotatsu-Redo](https://github.com/Kotatsu-Redo/Kotatsu-Redo) Android app*

[![Русский](https://img.shields.io/badge/Язык-Русский%20(по%20умолчанию)-1f6feb?style=for-the-badge)](./README.md)
[![English](https://img.shields.io/badge/Language-English-2ea44f?style=for-the-badge)](./README.en.md)

[![Windows](https://img.shields.io/badge/Windows-x86__64-0078d4?style=flat-square&logo=windows&logoColor=white)](#-installation)
[![Ubuntu](https://img.shields.io/badge/Ubuntu%20%2F%20Debian-.deb%20amd64-e95420?style=flat-square&logo=ubuntu&logoColor=white)](#-installation)
[![Arch Linux](https://img.shields.io/badge/Arch%20%2F%20CachyOS-.pkg.tar.zst-1793d1?style=flat-square&logo=archlinux&logoColor=white)](#-installation)
[![Sync](https://img.shields.io/badge/Kotatsu--Redo-Sync%20Compatible-7c3aed?style=flat-square)](#synchronization)
[![License](https://img.shields.io/badge/License-GPLv3-blue?style=flat-square)](./LICENSE)

[Download Release](https://github.com/vlad-sumkin/kotatsu-desktop/releases) • [Features](#-key-features) • [Sources](#-built-in-sources) • [Installation](#-installation) • [Shortcuts](#-keyboard-shortcuts)

</div>

---

> 📦 Source code is kept private for now: this repository distributes compiled prebuilt releases and documentation only.

## ✨ Key Features

- ⚡ **Native Rust Performance** — instant startup, silky-smooth scrolling, and tiny memory footprint with zero Electron or browser engine overhead.
- 🔄 **Full [Kotatsu-Redo](https://github.com/Kotatsu-Redo/Kotatsu-Redo) Sync** — favorites, categories, reading history, and progress sync natively with `sync.kotatsuredo.app` or your custom server.
- ☁️ **Google Drive Backup Sync (`.bk.zip`)** — compatible with Kotatsu-Redo Android backups via `rclone`.
- 📖 **Manga & Webtoon Reader** — continuous webtoon strip (next-chapter preloading & automatic tall-image slicing), paged modes, zoom, night/blue-light color filter, and auto-hiding cursor/HUD during scroll.
- ⇄ **Cross-Source Search & Migration** — accurate EN/RU search across all enabled catalogs showing chapter counts, plus source migration preserving library category and reading progress.
- 🎨 **Material You + Noctalia Themes** — 11 color palettes, Light/Dark/AMOLED Pure Black modes, font scaling, and live Russian/English UI switching.
- 🔔 **Updates & Offline Downloads** — new-chapter checks, `.cbz`/folder downloads, and automatic `1 GB` disk cache pruning.

---

## 📦 Installation

Download the package for your OS from [**Releases (`v0.2.0`)**](https://github.com/vlad-sumkin/kotatsu-desktop/releases):

### Windows (`x86_64`)
1. Download **`kotatsu-desktop-v0.2.0-windows-x86_64.zip`**.
2. Extract it anywhere and launch **`kotatsu-desktop.exe`**.

### Ubuntu / Debian / Linux Mint (`amd64 .deb`)
```bash
sudo apt install ./kotatsu-desktop_0.2.0_amd64.deb
```
*(Supports Ubuntu 22.04 LTS / 24.04+ and Debian 12+; dependencies are installed automatically.)*

### Arch Linux / CachyOS / EndeavourOS (`.pkg.tar.zst`)
```bash
sudo pacman -U kotatsu-desktop-0.2.0-1-x86_64.pkg.tar.zst
```

### Universal Linux Archive (`.tar.gz`)
```bash
tar -xzf kotatsu-desktop-v0.2.0-linux-x86_64.tar.gz
cd kotatsu-desktop-v0.2.0-linux-x86_64
./install.sh
```
Installs the binary into `~/.local/bin/kotatsu-desktop` along with the `.desktop` entry and `512×512` icon.

### Optional Linux Dependencies
- `webkit2gtk-4.1` + `python-gobject` (Ubuntu/Debian: `gir1.2-webkit2-4.1 python3-gi`) — in-app sign-in window for gated/18+ catalogs;
- `rclone` — manual Google Drive `.bk.zip` sync;
- `libnotify` (`notify-send`) — desktop notifications for new chapters.

---

## 🌐 Built-in Sources (23)

| Category | Sources |
| :--- | :--- |
| **Main Catalogs** | `MangaLib`, `ReManga`, `Senkuro`, `MangaBuff`, `Desu`, `TomiloLib`, `WaManga`, `MangaChan`, `MangaOneLove` |
| **Grouple Family** | `ReadManga`, `Usagi`, `MintManga`, `SelfManga`, `SeiManga` |
| **Comics & Other** | `Com-X`, `XComic (Russian)`, `Twokinds na russkom`, `SlashLib`, **Local Files (`.cbz` / `.zip`)** |
| **18+ (Disabled by default)** | `HentaiLib (18+)`, `AllHentai (18+)`, `YaoiChan (18+)`, `Nude-Moon (18+)` |

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Reader Action |
| :--- | :--- |
| `Esc` / `Backspace` | Exit reader (syncs progress for favorites) |
| `←` / `→` or `A` / `D` | Previous / Next page |
| `↑` / `↓` or `W` / `S` | Scroll up / down |
| `Ctrl + Wheel` / `+` `-` `0` | Zoom / reset zoom |
| `F11` | Toggle fullscreen |

---

## 📜 License & Disclaimer

- Sync-protocol compatible with [**Kotatsu-Redo**](https://github.com/Kotatsu-Redo/Kotatsu-Redo).
- Licensed under **GNU GPLv3** ([`LICENSE`](./LICENSE)).
- Content aggregator only; all manga and comic copyrights belong to their respective owners.
