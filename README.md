<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | 桌面圖示同步與備份工具 (Desktop Icon Sync)" width="300" />
</a>

<h1>桌面圖示同步與備份工具 (Desktop Icon Sync)</h1>

<p>備份與還原 Windows 桌面圖示位置配置，避免解析度切換或螢幕插拔導致圖示亂跳</p>

<p>
  <strong>繁體中文</strong> ·
  <a href="docs/readme/README_zh-CN.md">简体中文</a> ·
  <a href="docs/readme/README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/desktop-icon-sync/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/desktop-icon-sync?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本軟體為閉源免費軟體（Freeware），授權條款請見 [LICENSE](LICENSE)。

## 主要功能

- **多份桌面配置快照**：為桌面圖示位置建立快照並加入備註，方便辨認不同時期的配置。
- **還原圖示排列**：將快照中的圖示位置送給 Windows Explorer，依圖示顯示名稱比對後還原；桌面內容或顯示器配置改變時，建議先手動確認快照。
- **選用 Google Drive 同步**：登入 Google 帳號授權後，快照可同步到 Drive 的 appDataFolder 私人應用程式資料夾（免手動申請 OAuth 憑證）。
- **本機憑證保護與更新檔雜湊驗證**：OAuth 用戶端密碼與 refresh token 以 Windows DPAPI 保護；更新流程在安裝前比對更新清單中的 SHA-256。
- **多語介面**：包含繁體中文、簡體中文、英文與日文介面文字。

## 下載與驗證

前往 [GitHub Releases](https://github.com/robert820/desktop-icon-sync/releases/latest) 下載最新版本與查看更新紀錄。

| 檔案 | 大小 | VirusTotal |
| --- | --- | --- |
| `DesktopIconSync-v1.0.1.exe` | `6.35 MB` | [VirusTotal](https://www.virustotal.com/gui/file/5f19126b438df1b1b260298fae457571c69f2f70130f1041b4559f7cecc9042a) |

<details><summary><strong>SHA-256 雜湊值與驗證指令</strong></summary>

`5f19126b438df1b1b260298fae457571c69f2f70130f1041b4559f7cecc9042a`

```powershell
certutil -hashfile DesktopIconSync-v1.0.1.exe SHA256
```

</details>

> 本執行檔未購買商業 EV 程式碼簽章，部分防毒軟體可能出現啟發式誤報，建議下載後比對上方 SHA-256 雜湊值。

## 系統需求

| 作業系統 | 支援狀態 | 說明 |
| --- | --- | --- |
| Windows 11 (64-bit) | 完整支援 | 支援多螢幕與高 DPI；啟動、備份與還原已驗證 |
| Windows 10 (64-bit / 32-bit) | 完整支援 | 已實測啟動、備份、還原與 v1.0.1 關閉（結束碼 0） |
| Windows 8.1 / 8 (64-bit / 32-bit) | 完整支援 | v1.0.1 已於 64/32 位元實測啟動與關閉（結束碼 0） |
| Windows 7 SP1 (64-bit / 32-bit) | 完整支援 | 已實測備份與還原；v1.0.1 已於 64/32 位元實測關閉正常（無錯誤事件） |
| Windows XP SP3 (32-bit) | 本機支援 | 已實測啟動、繁中介面、本機備份與還原；不支援 Google 雲端登入 |

## 常見問題

<details>
<summary>Windows SmartScreen 顯示「已保護您的電腦」怎麼辦？</summary>

因獨立開發者工具未購買商業 EV 程式碼簽章，首次執行可能觸發 SmartScreen 警告。請點擊「**其他資訊**」→「**仍要執行**」，並確認檔案 SHA-256 與上方驗證表一致。

</details>

## 支援與官方專頁

- DEI 3C 官方部落格（介紹、教學與更新）：[blog.dei3c.com](https://blog.dei3c.com/2026/11/windows-desktop-icon-backup-sync.html)
- 下載與更新紀錄：[GitHub Releases](https://github.com/robert820/desktop-icon-sync/releases/latest)
- 問題回報與建議：[GitHub Issues](https://github.com/robert820/desktop-icon-sync/issues)

## 授權與第三方聲明

- 授權條款：[LICENSE](LICENSE)
- 第三方元件授權聲明：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
