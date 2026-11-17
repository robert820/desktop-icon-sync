<div align="center">

<a href="https://blog.dei3c.com" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | Desktop Icon Sync" height="70" />
</a>

<br /><br />

[繁體中文](../../README.md) · [简体中文](README_zh-CN.md) · **English**

# Desktop Icon Sync

### Snapshot your desktop icon layout before reinstalling, changing resolution or tidying up

[![Platform](https://img.shields.io/badge/Platform-Windows-blue?style=flat-square)](https://github.com/robert820/desktop-icon-sync)
[![License](https://img.shields.io/badge/License-Freeware-informational?style=flat-square)](../../LICENSE)
[![Status](https://img.shields.io/badge/Status-v1.0.0-brightgreen?style=flat-square)](#-current-status)

</div>

---

## 📖 Overview

Save your desktop icon layout before reinstalling Windows, changing the screen resolution or tidying up. **Desktop Icon Sync** backs up and restores icon positions locally and can optionally sync them to your private Google Drive app space so you can use them across your own computers.

It saves icon positions only, not the documents or files on your desktop.

---

## 📌 Current status

> Current version **v1.0.0**. It targets Windows XP SP3 and later; **it has been verified on real virtual machines running Windows XP SP3 and Windows 11** (XP: startup, Traditional Chinese interface, local backup and restore; Google sign-in is not supported on XP). Windows 7 and Windows 10 have not been re-tested with this version.

---

## ✨ Features

### 1. 🗂️ Backup cards per computer and Windows account
- One card per computer and Windows account, with a version picker for backups by date and time (newest selected by default). Name a card, add a note to any version, and after a reinstall merge an old computer's backups into this computer.

### 2. ↩️ Restore icon layout
- Press "Restore layout" next to a backup to put the icons that are still on your desktop back in place, matched by displayed name. If the backup was saved at a different screen resolution, you are asked whether to scale the positions. Restore is always started by you; the app never watches or changes your desktop on its own.

### 3. ☁️ Optional Google Drive sync
- After you sign in with Google, the backup list syncs to your private Drive `appDataFolder` (only the `drive.appdata` scope is requested). Sync only adds missing backups; it never overwrites or auto-deletes. Auto sync can be switched on or off and notes sync too. When deleting a backup you can choose to also remove it from Google cloud permanently (confirmation required, cannot be undone). If a sync fails, the stage and a reason code are shown, never any credentials.

### 4. 🔐 Local credential protection
- Google authorization data is protected with Windows DPAPI in the local config file.

### 5. 🧾 Verified updates
- The updater checks the SHA-256 from the update manifest before installing and rolls back if the new version does not start.

### 6. 🎨 Light / dark and multilingual UI
- Light and dark appearance, with Traditional Chinese, Simplified Chinese, English and Japanese UI.

---

## 💻 Scope & limitations

| Feature / environment | Requirement / status | Notes |
| :--- | :--- | :--- |
| Local backup & restore | Windows desktop | Restore matches icons by displayed name; check after desktop changes |
| Google Drive | Optional | Sign in with a Google account; only icon positions are stored, never desktop files |
| Sync behaviour | Adds missing backups | Never overwrites or restores the desktop automatically; cloud removal needs an explicit choice |
| 32-bit / 64-bit Windows | One executable | Built as a 32-bit program that runs on both 32-bit and 64-bit Windows |
| Windows XP SP3 | Verified (local features) | Startup, Traditional Chinese interface, backup and restore passed; Google sign-in is not supported because of the default XP browser; updating (download, SHA-256 check, install, restart) also passed |

---

## 🚀 Workflow

1. Launch the app and press "Create Backup" while your icon layout is stable; a note is optional.
2. To use backups across computers, connect your Google account and switch on auto sync.
3. After reinstalling or changing monitors, pick a version on the right card, press "Restore layout" and check the result.

---

## 📦 Download

Download `desktop-icon-sync.exe` from the [Releases page](https://github.com/robert820/desktop-icon-sync/releases). It is a single executable that works on both 32-bit and 64-bit Windows and needs no installation.

---

## 🖥️ Requirements

- **OS**: Windows desktop (XP SP3 and later; verified on XP SP3 and Windows 11, Windows 7 and 10 not re-tested with this version)
- **Cloud sync (optional)**: a Google account and an internet connection
- **Runtime**: native Rust executable; no .NET or VC++ redistributable required

---

## ❓ FAQ

<details>
<summary><b>Does it back up my desktop files to Google Drive?</b></summary>

No. It saves icon positions only, not the documents, shortcut targets, applications or wallpaper on your desktop.

</details>

<details>
<summary><b>Will every icon return to its exact place after a restore?</b></summary>

Not necessarily. Restore matches icons by displayed name and only handles icons that are still on the desktop, so changes to the desktop contents or monitor layout can affect the result. Create a new backup first and check the restore.

</details>

<details>
<summary><b>Does the app change my desktop by itself?</b></summary>

No. Creating a backup and restoring a layout are always started by you; sync only adds missing backups and never restores the desktop.

</details>

---

## 💬 Feedback & support

- 🐛 **Bug reports & feature requests**: please use the [Issues page](https://github.com/robert820/desktop-icon-sync/issues).
- 🌐 **DEI Tech official website**: [https://blog.dei3c.com](https://blog.dei3c.com)
- 📧 **Support & business inquiries**: please contact us through the official website.

---

## 📄 License

This software is released under a Proprietary Freeware license. See the [LICENSE](../../LICENSE) file for the full terms and disclaimers.

- Third-party components: this software uses Slint (Royalty-Free License), YY-Thunks (MIT) and several open-source Rust crates; see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md) for the notices.

<a href="https://slint.dev"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.png">
  <img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.png" alt="Made with Slint" width="160">
</picture></a>
