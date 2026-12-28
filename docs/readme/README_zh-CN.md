<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | Windows 便签转移工具 (Sticky Migrator)" width="300" />
</a>

<h1>Windows 便签转移工具 (Sticky Migrator)</h1>

<p>单一执行文件的便签搬家工具：Windows 7 至 11 之间双向转移内置便签</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <strong>简体中文</strong> ·
  <a href="README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/sticky-migrator/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/sticky-migrator?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%207--11-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本工具为闭源免费软件（Freeware），本仓库仅提供说明、Releases 与 Issues，不含源代码。本项目持续开发中。授权条款请见 [LICENSE](../../LICENSE)。

<p align="center"><img src="../../docs/assets/ui-main.png" alt="Sticky Migrator 主界面（示例便签）" width="640" /></p>

## 主要功能

- 双向 `.stpkg` 转移：旧版便签（`.snt`）与 Windows 10 / 11 新版（`plum.sqlite`）之间互转。
- Windows 10 / 11 之间双向转移便签图片；目标是旧版便签（`.snt`）时，图片另存到文件夹并提示位置。
- 写入前自动创建还原点，可回滚（含本次导入新增的图片）。
- 合并新增（自动去重）或清空覆盖。
- 一键关闭锁定中的便签，并自动重新扫描。
- 保留繁体中文内容与 6 色底色。
- 繁体中文、简体中文、英文界面，支持深色与浅色模式。

## 下载与验证

前往 [GitHub Releases](https://github.com/robert820/sticky-migrator/releases/latest) 下载最新版本与查看更新记录。

| 文件 | 大小 | VirusTotal |
| --- | --- | --- |
| [StickyMigrator-v1.0.1.exe](https://github.com/robert820/sticky-migrator/releases/latest) | `11.14 MB`（`11,685,376 bytes`） | [0/70](https://www.virustotal.com/gui/file/783b55b28ad090cc8eb5617f05828391e8f01e0cbe58fc8d9175984212541a7f) |

`StickyMigrator-v1.0.1.exe` 为 32 位与 64 位通用的单一执行文件，免安装。

<details><summary><strong>SHA-256 哈希值与验证命令</strong></summary>

`783b55b28ad090cc8eb5617f05828391e8f01e0cbe58fc8d9175984212541a7f`

```powershell
certutil -hashfile StickyMigrator-v1.0.1.exe SHA256
```

[VirusTotal](https://www.virustotal.com/gui/file/783b55b28ad090cc8eb5617f05828391e8f01e0cbe58fc8d9175984212541a7f)

</details>

> 本执行文件未购买商业 EV 代码签名，2026-12-28 VirusTotal 扫描为 0/70 全部通过；建议下载后比对 SHA-256 哈希值。

## 更新记录

- **v1.0.1（2026-12-28）**
  - 改为使用 `win_compat::run_gui_thread()` 隔离 Slint 事件循环，修复链接 `YY_Thunks_for_Win7.obj` 于主线程退出清理 TLS 引发的关闭闪退（`0xC0000005`）。
  - Release 调整为 `opt-level = 2`，消除 Microsoft Defender ML 误报（VirusTotal `0/70` 全绿）。
  - `win10-x64` 与 `win7-32` 代表性虚拟机复验 `WM_CLOSE` 2/2 均为 `0x00000000`、`Event ID 1000 = 0`。

## 快速上手

1. 在旧电脑运行 `StickyMigrator-v1.0.1.exe`，勾选便签后导出为 `.stpkg`。
2. 把 `.stpkg` 复制到新电脑，运行同一个程序并到“导入还原”打开它。
3. 关闭便签后开始安全导入。

## 系统要求

| 操作系统 | 实测状态 | 说明 |
| --- | --- | --- |
| Windows 11 64 位 | 实机验收通过（文字便签） | `Win8.1` 导出至 `Win11` 原生 `plum.sqlite` 导入、便笺显示、Microsoft 账号云同步；含图片的转移尚未验证 |
| Windows 10 32 位 | 虚拟机实测通过（`v1.0.1` 关闭稳定性 PASS） | 含图片导入后原生便笺正确显示、再导出图片内容一致、回滚、更新检查；`v1.0.1` 启动与关闭稳定性实测 PASS |
| Windows 10 64 位 | 虚拟机实测通过（导出未验证；`v1.0.1` 关闭稳定性 PASS） | 启动系统内置便笺、安全关闭重新扫描、含图片导入后原生便笺正确显示、回滚；更新检查于先前构建通过；`v1.0.1` `win10-x64` 复验启动与关闭 `0x00000000`／EV1000=0 |
| Windows 8.1／8 | 虚拟机实测通过（`v1.0.1` 关闭稳定性 PASS） | 32 位：`.snt` 导入与导出、回滚；64 位：`.snt` 导入、关闭便签、回滚；`v1.0.1` 启动与关闭稳定性实测 PASS |
| Windows 7 SP1 | 虚拟机实测通过（`v1.0.1` 关闭稳定性 PASS） | `.snt` 导入与导出、回滚、图片另存提示、启动内置便签；`v1.0.1` `win7-32` 复验启动与关闭 `0x00000000`／EV1000=0；未启用 TLS 1.2 或根证书过旧的系统，检查更新可能失败，请改到 Releases 下载 |

`v1.0.1`（`783b55b2`）已修复先前 `v1.0.0`（`c658bd9c`）关闭窗口触发 `0xC0000005` 的问题；迁移核心功能之各系统验证于先前构建完成。

## 常见问题

<details>
<summary>Windows SmartScreen 显示“已保护你的电脑”怎么办？</summary>

请先确认文件 SHA-256 与上方一致，再点击“更多信息”与“仍要运行”。

</details>

<details>
<summary>登录 Microsoft 账号时要注意什么？</summary>

云同步可能把已同步的便签还原回来，覆盖或重复导入结果。

</details>

<details>
<summary>程序会联网做什么？</summary>

只在检查新版本时连接 GitHub（可在设置关闭自动检查）。便签在本机处理，不会上传。

</details>

## 支持与官方页面

- 得翼科技 DEI 3C 官方博客：[blog.dei3c.com](https://blog.dei3c.com/)
- 下载与更新记录：[GitHub Releases](https://github.com/robert820/sticky-migrator/releases/latest)
- 问题反馈与建议：[GitHub Issues](https://github.com/robert820/sticky-migrator/issues)

## 授权与第三方声明

- [LICENSE](../../LICENSE)
- [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
