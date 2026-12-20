<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="DEI 3C | Desktop Icon Sync" width="300" />
</a>

<h1>Desktop Icon Sync</h1>

<p>Backup and restore Windows desktop icon positions across resolution or monitor changes</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <a href="README_zh-CN.md">简体中文</a> ·
  <strong>English</strong>
</p>

<p>
  <a href="https://github.com/robert820/desktop-icon-sync/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/desktop-icon-sync?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> This software is proprietary freeware. See [LICENSE](../../LICENSE) for terms.

## Key Features

- **Multiple desktop layout snapshots**: Save icon positions as snapshots with a note so you can tell layouts from different times apart.
- **Restore icon layout**: Sends the saved positions to Windows Explorer and matches them by icon display name; after the desktop or monitor setup changes, review the snapshot first.
- **Optional Google Drive sync**: After setting up a Google OAuth desktop client and connecting, snapshots can sync to the private appDataFolder in Drive.
- **Local credential protection and update hash check**: The OAuth client secret and refresh token are protected with Windows DPAPI; updates are verified against the SHA-256 in the update manifest before installation.
- **Multilingual UI**: Includes Traditional Chinese, Simplified Chinese, English and Japanese interface text.

## Download & Verification

Visit [GitHub Releases](https://github.com/robert820/desktop-icon-sync/releases/latest) to download the latest version and view release notes.

| File | Size | VirusTotal |
| --- | --- | --- |
| `DesktopIconSync-v1.0.0.exe` | `6.36 MB` | [VirusTotal](https://www.virustotal.com/gui/file/bf9ded4401606ff34deb9c7351552c12f974f4d86eb16650659e9cd2cd0fe4fa) |

<details><summary><strong>SHA-256 Hash and Verification Command</strong></summary>

`bf9ded4401606ff34deb9c7351552c12f974f4d86eb16650659e9cd2cd0fe4fa`

```powershell
certutil -hashfile DesktopIconSync-v1.0.0.exe SHA256
```

</details>

## System Requirements

| OS | Support | Notes |
| --- | --- | --- |
| Windows 11 / 10 (64-bit / 32-bit) | Full Support | Multi-monitor & High-DPI supported |
| Windows 7 SP1 | Full Support | Portable single executable |

## Support & Official Page

- DEI 3C official blog (overview, guides and updates): [blog.dei3c.com](https://blog.dei3c.com/2026/11/windows-desktop-icon-backup-sync.html)
- Downloads and release notes: [GitHub Releases](https://github.com/robert820/desktop-icon-sync/releases/latest)
- Issues: [GitHub Issues](https://github.com/robert820/desktop-icon-sync/issues)

## License & Third-Party Notices

- License: [LICENSE](../../LICENSE)
- Third-Party Notices: [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
