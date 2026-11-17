<div align="center">

<a href="https://blog.dei3c.com" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | Desktop Icon Sync" height="70" />
</a>

<br /><br />

[繁体中文](../../README.md) · **简体中文** · [English](README_en.md)

# 桌面图标备份与同步

### 重装、换分辨率或整理桌面前，先保存桌面图标排列

[![Platform](https://img.shields.io/badge/Platform-Windows-blue?style=flat-square)](https://github.com/robert820/desktop-icon-sync)
[![License](https://img.shields.io/badge/License-Freeware-informational?style=flat-square)](../../LICENSE)
[![Status](https://img.shields.io/badge/Status-v1.0.0-brightgreen?style=flat-square)](#-目前状态)

</div>

---

## 📖 软件简介

重装 Windows、更换屏幕分辨率或整理桌面前，先保存桌面图标排列。**Desktop Icon Sync** 可在本机备份与恢复图标位置，并可选择同步到 Google Drive 私有应用空间，方便在自己的多台电脑之间使用。

工具保存的是“图标位置”，不是桌面上的文档或文件内容。

---

## 📌 当前状态

> 当前版本 **v1.0.0**。以 Windows XP SP3 及以上为目标；**已在 Windows XP SP3 与 Windows 11 真机验证**（XP：启动、繁体中文界面、本机备份与还原；XP 不支持 Google 云端登录）。Windows 7／10 尚未用此版本重新测试。

---

## ✨ 功能介绍

### 1. 🗂️ 按电脑与 Windows 账户分组的备份卡片
- 每台电脑＋每个 Windows 账户一张卡片，卡片内用版本下拉切换不同日期时间的备份，默认是最新一份。可给卡片起别名、给每个版本加备注；重装后可把旧电脑的备份“并入当前电脑”。

### 2. ↩️ 恢复图标排列
- 在备份旁点击“恢复排列”，按图标显示名称匹配并恢复仍在桌面的图标。若备份时的屏幕分辨率与现在不同，会先询问是否按比例缩放位置。恢复始终由您手动触发，程序不会自动监控或改动桌面。

### 3. ☁️ 可选 Google Drive 同步
- 使用 Google 账号授权后，备份列表同步到 Drive 的私有 `appDataFolder`（仅请求 `drive.appdata` 范围）。同步只“补齐缺少的备份”，不覆盖、不自动删除；可开关自动同步，备注也会同步。需要时可在删除备份时选择“同时从 Google 云端永久移除”（需确认，无法恢复）。同步失败时会显示阶段与原因代码，不含任何凭据。

### 4. 🔐 本机凭据保护
- Google 授权数据以 Windows DPAPI 保护后保存在本机配置文件中。

### 5. 🧾 更新包哈希校验
- 更新流程在安装前比对更新清单中的 SHA-256；新版本无法启动时会回退。

### 6. 🎨 浅色／深色与多语言界面
- 提供浅色与深色外观，以及繁体中文、简体中文、英文和日文界面。

---

## 💻 支持范围与限制

| 功能／环境 | 要求或状态 | 备注 |
| :--- | :--- | :--- |
| 本机备份与恢复 | Windows 桌面 | 恢复按图标显示名称匹配；桌面变动后请先检查 |
| Google Drive | 可选 | 使用 Google 账号授权；只保存图标位置，不含桌面文件 |
| 同步行为 | 补齐缺少的备份 | 不覆盖、不自动恢复桌面；云端删除需明确勾选 |
| 32／64 位 Windows | 同一个可执行文件 | 以 32 位程序构建，可在 32 位和 64 位 Windows 运行 |
| Windows XP SP3 | 已真机验证（本机功能） | 启动、繁体中文界面、备份与还原已通过；Google 云端登录因 XP 默认浏览器限制不支持，更新功能已实测通过 |

---

## 🚀 使用流程

1. 启动程序，在桌面图标排列稳定时点击“创建备份”，可填写可选备注。
2. 需要跨电脑使用时，连接 Google 账号并开启自动同步。
3. 重装或调整显示器后，在对应卡片选好版本，点击“恢复排列”并检查结果。

---

## 📦 下载与使用说明

请到 [Releases 页面](https://github.com/robert820/desktop-icon-sync/releases) 下载 `desktop-icon-sync.exe`。这是单个可执行文件，32 位和 64 位 Windows 都可使用，无需安装。

---

## 🖥️ 系统与环境要求

- **操作系统**：Windows 桌面环境（XP SP3 及以上；已在 XP SP3 与 Windows 11 真机验证，Windows 7／10 尚未用此版本重测）
- **云端同步（可选）**：Google 账号与网络连接
- **运行环境**：原生 Rust 可执行文件，无需额外安装 .NET 或 VC++ 运行库

---

## ❓ 常见问题 (FAQ)

<details>
<summary><b>这个工具会把桌面文件也备份到 Google Drive 吗？</b></summary>

不会。工具只保存桌面图标的位置，不备份桌面上的文档、快捷方式本体、应用程序或壁纸。

</details>

<details>
<summary><b>恢复后所有图标一定会回到原位置吗？</b></summary>

不一定。恢复会按图标显示名称匹配，只处理当前仍在桌面的图标；桌面内容或屏幕配置变动可能影响结果。建议先创建一份新备份，再确认恢复结果。

</details>

<details>
<summary><b>程序会自动改动我的桌面吗？</b></summary>

不会。创建备份与恢复排列都由您手动触发；同步只会补齐备份列表，不会自动恢复桌面。

</details>

---

## 💬 问题反馈与支持

- 🐛 **错误回报与功能建议**：欢迎至本项目的 [Issues 页面](https://github.com/robert820/desktop-icon-sync/issues) 提出。
- 🌐 **得翼科技官方网站**：[https://blog.dei3c.com](https://blog.dei3c.com)
- 📧 **技术支持与商务洽询**：请通过官方网站联系我们。

---

## 📄 授权条款 (License)

本软件采用专有免费软件授权（Proprietary Freeware），完整授权规范、使用条款与免责声明请参阅 [LICENSE](../../LICENSE) 文件。

- 第三方组件：本软件使用 Slint（Royalty-Free License）、YY-Thunks（MIT）与多个开源 Rust 套件，授权声明请见 [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)。

<a href="https://slint.dev"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.png">
  <img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.png" alt="Made with Slint" width="160">
</picture></a>
