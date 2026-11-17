<div align="center">

<a href="https://blog.dei3c.com" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | Desktop Icon Sync" height="70" />
</a>

<br /><br />

**繁體中文** · [简体中文](docs/readme/README_zh-CN.md) · [English](docs/readme/README_en.md)

# 桌面圖示備份與同步

### 重灌、換解析度或整理桌面前，先保存桌面圖示排列

[![Platform](https://img.shields.io/badge/Platform-Windows-blue?style=flat-square)](https://github.com/robert820/desktop-icon-sync)
[![License](https://img.shields.io/badge/License-Freeware-informational?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-v1.0.0-brightgreen?style=flat-square)](#-目前狀態)

</div>

---

## 📖 軟體簡介

重灌 Windows、更換螢幕解析度或整理桌面前，先保存桌面圖示排列。**Desktop Icon Sync** 可在本機備份與還原圖示位置，並可選擇同步到 Google Drive 私人應用程式空間，方便在自己的多台電腦之間使用。

工具保存的是「圖示位置」，不是桌面上的文件或檔案內容。

---

## 📌 目前狀態

> 目前版本 **v1.0.0**。以 Windows XP SP3 以上為目標；**已在 Windows XP SP3 與 Windows 11 實機驗證**（XP：啟動、繁中介面、本機備份與還原；XP 不支援 Google 雲端登入）。Windows 7／10 尚未以此版本重新測試。

---

## ✨ 功能介紹

### 1. 🗂️ 依電腦與 Windows 帳號分組的備份卡片
- 每台電腦＋每個 Windows 帳號一張卡片，卡片內用版本選單切換不同日期時間的備份，預設是最新一筆。可替卡片取別名、替每個版本加備註；重灌後可把舊電腦的備份「併入目前電腦」。

### 2. ↩️ 還原圖示排列
- 在備份旁按「還原排列」，依圖示顯示名稱比對並還原仍在桌面的圖示。若備份當時的螢幕解析度與現在不同，會先詢問是否等比例縮放位置。還原永遠由您手動觸發，程式不會自動監控或改動桌面。

### 3. ☁️ 選用 Google Drive 同步
- 使用 Google 帳號授權後，備份清單同步到 Drive 的私人 `appDataFolder`（僅請求 `drive.appdata` 範圍）。同步只「補齊缺少的備份」，不覆寫、不自動刪除；可開關自動同步，備註會跟著同步。需要時可在刪除備份時選擇「同時從 Google 雲端永久移除」（需確認，無法復原）。同步失敗時會顯示階段與原因代碼，不含任何憑證。

### 4. 🔐 本機憑證保護
- Google 授權資料以 Windows DPAPI 保護後存放於本機設定檔。

### 5. 🧾 更新檔雜湊驗證
- 更新流程在安裝前比對更新清單中的 SHA-256；新版無法啟動時會回復。

### 6. 🎨 淺色／深色與多語介面
- 提供淺色與深色外觀，以及繁體中文、簡體中文、英文與日文介面。

---

## 💻 支援範圍與限制

| 功能／環境 | 需求或狀態 | 備註 |
| :--- | :--- | :--- |
| 本機備份與還原 | Windows 桌面 | 還原依圖示顯示名稱比對；桌面變動後請先檢查 |
| Google Drive | 選用 | 使用 Google 帳號授權；只存圖示位置，不含桌面檔案 |
| 同步行為 | 補齊缺少的備份 | 不覆寫、不自動還原桌面；雲端刪除需明確勾選 |
| 32／64 位元 Windows | 同一個執行檔 | 以 32 位元程式建置，可在 32 位元與 64 位元 Windows 執行 |
| Windows XP SP3 | 已實機驗證（本機功能） | 啟動、繁中介面、備份與還原已通過；Google 雲端登入因 XP 預設瀏覽器限制不支援，更新功能已實測通過 |

---

## 🚀 使用流程

1. 啟動程式，在桌面圖示排列穩定時按「建立備份」，可填入選填備註。
2. 需要跨電腦使用時，連線 Google 帳號並開啟自動同步。
3. 重灌或調整顯示器後，在對應卡片選好版本，按「還原排列」並檢查結果。

---

## 📦 下載與使用說明

請至 [Releases 頁面](https://github.com/robert820/desktop-icon-sync/releases) 下載 `desktop-icon-sync.exe`。這是單一執行檔，32 位元與 64 位元 Windows 都可使用，無須安裝。

---

## 🖥️ 系統與環境需求

- **作業系統**：Windows 桌面環境（XP SP3 以上；已在 XP SP3 與 Windows 11 實機驗證，Windows 7／10 尚未以此版本重測）
- **雲端同步（選用）**：Google 帳號與網路連線
- **執行環境**：原生 Rust 執行檔，無須額外安裝 .NET 或 VC++ 可轉發套件

---

## ❓ 常見問題 (FAQ)

<details>
<summary><b>這個工具會把桌面檔案也備份到 Google Drive 嗎？</b></summary>

不會。工具只保存桌面圖示的位置，不備份桌面上的文件、捷徑本體、應用程式或桌布。

</details>

<details>
<summary><b>還原後所有圖示一定會回到原位置嗎？</b></summary>

不一定。還原會依圖示顯示名稱比對，只處理目前仍在桌面的圖示；桌面內容或螢幕配置變動可能影響結果。建議先建立一份新備份，再確認還原結果。

</details>

<details>
<summary><b>程式會自動改動我的桌面嗎？</b></summary>

不會。建立備份與還原排列都由您手動觸發；同步只會補齊備份清單，不會自動還原桌面。

</details>

---

## 💬 問題反饋與支援

- 🐛 **錯誤回報與功能建議**：歡迎至本專案的 [Issues 頁面](https://github.com/robert820/desktop-icon-sync/issues) 提出。
- 🌐 **得翼科技官方網站**：[https://blog.dei3c.com](https://blog.dei3c.com)
- 📧 **技術支援與商務洽詢**：請透過官方網站聯繫我們。

---

## 📄 授權條款 (License)

本軟體採用專有免費軟體授權（Proprietary Freeware），完整授權規範、使用條款與免責聲明請參閱 [LICENSE](LICENSE) 檔案。

- 第三方元件：本軟體使用 Slint（Royalty-Free License）、YY-Thunks（MIT）與多個開源 Rust 套件，授權聲明請見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

<a href="https://slint.dev"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.png">
  <img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.png" alt="Made with Slint" width="160">
</picture></a>
