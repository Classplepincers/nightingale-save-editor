<div align="center">

<a href="https://classplepincers.github.io/nightingale-save-editor/"><img src="assets/hero.svg" alt="Nightingale Save Editor banner" width="880"></a>

# Nightingale Save Editor

**Resource editor, stat editor and realm data in one offline panel.**

[![Version](https://img.shields.io/badge/version-1.0.0-8b5cf6?style=for-the-badge)](https://classplepincers.github.io/nightingale-save-editor/) [![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078d4?style=for-the-badge&logo=windows)](https://classplepincers.github.io/nightingale-save-editor/) [![License](https://img.shields.io/badge/license-MIT-16a34a?style=for-the-badge)](LICENSE)  

[![⬇️ Download latest build](https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-LATEST%20BUILD-dc2626?style=for-the-badge&logo=github&logoColor=white&labelColor=18171f)](https://classplepincers.github.io/nightingale-save-editor/)

*Free · offline · Windows 10/11 — no account, no telemetry.*

*The archive ships with a short access code, shown on the download page — the hosting provider requires it to serve the file.*

💡 **Good to know:** never touches game servers: it reads and writes only local files you point it at.

</div>

<div align="center">

<a href="#features">Features</a> · <a href="#download">Download</a> · <a href="#faq">FAQ</a> · <a href="#requirements">Requirements</a>

</div>

---

## 📖 Why You Need This

If you spend time in Nightingale, you already know the routine: half the work is remembering what you changed, where and when. This panel keeps that routine in one window, working on your own files without touching core game data and without an internet connection.


<a id="features"></a>

### ⚡ Key Features

| Feature | What it does |
|---|---|
| **Resource editor** | Add entries by ID or name, reorder them with a click, and the file on disk is rewritten only after the integrity check passes. |
| **Stat editor** | The table reopens with your last session already filled in — values live in a folder next to the app, so moving to another PC is a plain copy-paste. |
| **Realm data** | Duplicate any row to start a new variant: tweaking Nightingale setups keeps the old numbers stored underneath, untouched, for an honest comparison later. |
| **Backups** | Nothing leaves your machine — no cloud sync, no analytics pings, just a file you can open in Notepad and read line by line yourself. |
| **Saved profiles** | Checks the file before writing it: a malformed value is rejected on the spot and the previous file stays intact instead of partially saved. |
| **Quick restore** | Type a value, press Enter, and it is on disk; the undo buffer keeps the last 20 edits, so a fat-fingered number never costs a session. |

<a id="download"></a>

## 📥 Download & Installation

1. **Download** the archive using the button at the top of this page.
2. **Extract** it with WinRAR or 7-Zip using the access code shown on the download page.
3. **Launch** the tool and point it at your game folder — it only writes where you choose.
4. **Run as Administrator only if** that folder is protected (e.g. inside Program Files); otherwise the normal start is enough.

The panel does not need to stay open: values are stored as you set them and reloaded the next time.

<a id="faq"></a>

## ❓ FAQ

<details>
<summary><b>Is this safe to use?</b></summary>

Yes. The tool works only with your local files: no code injection, no connection to game servers, nothing leaves your PC. It is the same kind of utility as a save editor or a config manager.
</details>

<details>
<summary><b>Does it work with Steam, Epic and GOG?</b></summary>

Yes. The tool looks for the Nightingale folder wherever your launcher put it, so Steam, Epic and GOG installs are handled the same way; if the auto-detected path is wrong, point it at the folder yourself.
</details>

<details>
<summary><b>Why does Windows Defender flag the download?</b></summary>

New unsigned tools that edit local files are often flagged by heuristic engines as a false positive: the warning is about the missing signature, not about a virus. Add the folder to Defender exclusions if it keeps removing the file.
</details>

<details>
<summary><b>Does it need an internet connection?</b></summary>

No. Every feature works offline — the tool only reads and writes files on your own machine.
</details>

<a id="requirements"></a>

## 🛠️ System Requirements

| | |
|---|---|
| **OS** | Windows 10 (1903+) or Windows 11, 64-bit |
| **RAM** | 2 GB |
| **Storage** | user-writable folder (not Program Files) |
| **Permissions** | admin only for protected folders (e.g. Program Files) |

<div align="center">

<i>© 2026 Nightingale Save Editor · Not affiliated with the game's publisher or developer. · Free offline desktop utility, shipped as-is.</i>

</div>
