<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | 桌面图标同步与备份工具 (Desktop Icon Sync)" width="300" />
</a>

<h1>桌面图标同步与备份工具 (Desktop Icon Sync)</h1>

<p>备份与还原 Windows 桌面图标位置配置，避免分辨率切换或屏幕插拔导致图标乱跳</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <strong>简体中文</strong> ·
  <a href="README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/desktop-icon-sync/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/desktop-icon-sync?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本软件为闭源免费软件（Freeware），授权条款请见 [LICENSE](../../LICENSE)。

## 主要功能

- **多份桌面配置快照**：为桌面图标位置创建快照并加入备注，方便辨认不同时期的配置。
- **还原图标排列**：将快照中的图标位置送给 Windows Explorer，依图标显示名称比对后还原；桌面内容或显示器配置改变时，建议先手动确认快照。
- **选用 Google Drive 同步**：完成 Google OAuth 桌面应用程序设置并连接后，快照可同步到 Drive 的 appDataFolder 私人应用程序文件夹。
- **本机凭证保护与更新档哈希验证**：OAuth 用户端密码与 refresh token 以 Windows DPAPI 保护；更新流程在安装前比对更新清单中的 SHA-256。
- **多语接口**：包含繁体中文、简体中文、英文与日文接口文本。

## 下载与验证

前往 [GitHub Releases](https://github.com/robert820/desktop-icon-sync/releases/latest) 下载最新版本与查看更新记录。

| 文件 | 大小 | VirusTotal |
| --- | --- | --- |
| `DesktopIconSync-v1.0.1.exe` | `6.35 MB` | [VirusTotal](https://www.virustotal.com/gui/file/5f19126b438df1b1b260298fae457571c69f2f70130f1041b4559f7cecc9042a) |

<details><summary><strong>SHA-256 哈希值与验证指令</strong></summary>

`5f19126b438df1b1b260298fae457571c69f2f70130f1041b4559f7cecc9042a`

```powershell
certutil -hashfile DesktopIconSync-v1.0.1.exe SHA256
```

</details>

## 系统需求

| 操作系统 | 支持状态 | 说明 |
| --- | --- | --- |
| Windows 11 (64-bit) | 完整支持 | 支持多屏幕与高 DPI；启动、备份与还原已验证 |
| Windows 10 (64-bit / 32-bit) | 完整支持 | 已实测启动、备份、还原与 v1.0.1 关闭（退出码 0） |
| Windows 8.1 / 8 (64-bit / 32-bit) | 完整支持 | v1.0.1 已于 64/32 位实测启动与关闭（退出码 0） |
| Windows 7 SP1 (64-bit / 32-bit) | 完整支持 | 已实测备份与还原；v1.0.1 已于 64/32 位实测关闭正常（无错误事件） |
| Windows XP SP3 (32-bit) | 本地支持 | 已实测启动、繁中界面、本地备份与还原；不支持 Google 云端登录 |

## 支持与官方专页

- DEI 3C 官方博客（介绍、教程与更新）：[blog.dei3c.com](https://blog.dei3c.com/2026/11/windows-desktop-icon-backup-sync.html)
- 下载与更新记录：[GitHub Releases](https://github.com/robert820/desktop-icon-sync/releases/latest)
- 问题反馈与建议：[GitHub Issues](https://github.com/robert820/desktop-icon-sync/issues)

## 授权与第三方声明

- 授权条款：[LICENSE](../../LICENSE)
- 第三方组件授权声明：[THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
