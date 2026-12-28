<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | Windows 便利貼轉移工具 (Sticky Migrator)" width="300" />
</a>

<h1>Windows 便利貼轉移工具 (Sticky Migrator)</h1>

<p>單一執行檔的便利貼搬家工具：Windows 7 至 11 之間雙向轉移內建便利貼</p>

<p>
  <strong>繁體中文</strong> ·
  <a href="docs/readme/README_zh-CN.md">简体中文</a> ·
  <a href="docs/readme/README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/sticky-migrator/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/sticky-migrator?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%207--11-0078D4?style=flat-square" alt="Platform" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本工具為閉源免費軟體（Freeware），本倉庫僅提供說明、Releases 與 Issues，不含原始碼。本專案持續開發中。授權條款請見 [LICENSE](LICENSE)。

<p align="center"><img src="docs/assets/ui-main.png" alt="Sticky Migrator 主畫面（範例便箋）" width="640" /></p>

## 主要功能

- 雙向 `.stpkg` 轉移：舊版便利貼（`.snt`）與 Windows 10 / 11 新版（`plum.sqlite`）之間互轉。
- Windows 10 / 11 之間雙向轉移便箋圖片；目標是舊版便利貼（`.snt`）時，圖片另存到資料夾並提示位置。
- 寫入前自動建立還原點，可回滾（含本次匯入新增的圖片）。
- 合併新增（自動去重）或清空覆蓋。
- 一鍵關閉鎖定中的便利貼，並自動重新掃描。
- 保留繁體中文內容與 6 色底色。
- 繁體中文、簡體中文、英文介面，支援深色與淺色模式。

## 下載與驗證

前往 [GitHub Releases](https://github.com/robert820/sticky-migrator/releases/latest) 下載最新版本與查看更新紀錄。

| 檔案 | 大小 | VirusTotal |
| --- | --- | --- |
| [StickyMigrator-v1.0.1.exe](https://github.com/robert820/sticky-migrator/releases/latest) | `11.14 MB`（`11,685,376 bytes`） | [0/70](https://www.virustotal.com/gui/file/783b55b28ad090cc8eb5617f05828391e8f01e0cbe58fc8d9175984212541a7f) |

`StickyMigrator-v1.0.1.exe` 為 32 位元與 64 位元通用的單一執行檔，免安裝。

<details><summary><strong>SHA-256 雜湊值與驗證指令</strong></summary>

`783b55b28ad090cc8eb5617f05828391e8f01e0cbe58fc8d9175984212541a7f`

```powershell
certutil -hashfile StickyMigrator-v1.0.1.exe SHA256
```

[VirusTotal](https://www.virustotal.com/gui/file/783b55b28ad090cc8eb5617f05828391e8f01e0cbe58fc8d9175984212541a7f)

</details>

> 本執行檔未購買商業 EV 程式碼簽章，2026-12-28 VirusTotal 掃描為 0/70 全數通過；建議下載後比對 SHA-256 雜湊值。

## 更新紀錄

- **v1.0.1（2026-12-28）**
  - 改以 `win_compat::run_gui_thread()` 隔離 Slint 事件迴圈，修正連結 `YY_Thunks_for_Win7.obj` 於主執行緒退出清理 TLS 引發的關閉閃退（`0xC0000005`）。
  - Release 調整為 `opt-level = 2`，消除 Microsoft Defender ML 誤報（VirusTotal `0/70` 全綠）。
  - `win10-x64` 與 `win7-32` 代表性 VM 複驗 `WM_CLOSE` 2/2 皆為 `0x00000000`、`Event ID 1000 = 0`。

## 快速上手

1. 在舊電腦執行 `StickyMigrator-v1.0.1.exe`，勾選便箋後匯出為 `.stpkg`。
2. 把 `.stpkg` 複製到新電腦，執行同一個程式並到「匯入還原」開啟它。
3. 關閉便利貼後開始安全匯入。

## 系統需求

| 作業系統 | 實測狀態 | 說明 |
| --- | --- | --- |
| Windows 11 64 位元 | 實機驗收通過（文字便箋） | `Win8.1` 匯出至 `Win11` 原生 `plum.sqlite` 匯入、自黏便箋顯示、Microsoft 帳號雲端同步；含圖片的轉移尚未驗證 |
| Windows 10 32 位元 | 虛擬機實測通過（`v1.0.1` 關閉穩定性 PASS） | 含圖片匯入後原生便利貼正確顯示、再匯出圖片內容一致、回滾、更新檢查；`v1.0.1` 啟動與關閉穩定性實測 PASS |
| Windows 10 64 位元 | 虛擬機實測通過（匯出未驗證；`v1.0.1` 關閉穩定性 PASS） | 啟動系統內建便利貼、安全關閉重掃、含圖片匯入後原生便利貼正確顯示、回滾；更新檢查於先前建置通過；`v1.0.1` `win10-x64` 複驗啟動與關閉 `0x00000000`／EV1000=0 |
| Windows 8.1／8 | 虛擬機實測通過（`v1.0.1` 關閉穩定性 PASS） | 32 位元：`.snt` 匯入與匯出、回滾；64 位元：`.snt` 匯入、關閉便利貼、回滾；`v1.0.1` 啟動與關閉穩定性實測 PASS |
| Windows 7 SP1 | 虛擬機實測通過（`v1.0.1` 關閉穩定性 PASS） | `.snt` 匯入與匯出、回滾、圖片另存提示、啟動內建便利貼；`v1.0.1` `win7-32` 複驗啟動與關閉 `0x00000000`／EV1000=0；未啟用 TLS 1.2 或根憑證過舊的系統，檢查更新可能失敗，請改到 Releases 下載 |

`v1.0.1`（`783b55b2`）已修復先前 `v1.0.0`（`c658bd9c`）關閉視窗觸發 `0xC0000005` 的問題；遷移核心功能之各系統驗證於先前建置完成。

## 常見問題

<details>
<summary>Windows SmartScreen 顯示「已保護您的電腦」怎麼辦？</summary>

請先確認檔案 SHA-256 與上方一致，再點擊「其他資訊」與「仍要執行」。

</details>

<details>
<summary>登入 Microsoft 帳號時要注意什麼？</summary>

雲端同步可能把已同步的便箋還原回來，覆蓋或重複匯入結果。

</details>

<details>
<summary>程式會連網做什麼？</summary>

只在檢查新版本時連線 GitHub（可在設定關閉自動檢查）。便箋在本機處理，不會上傳。

</details>

## 支援與官方專頁

- 得翼科技 DEI 3C 官方部落格：[blog.dei3c.com](https://blog.dei3c.com/)
- 下載與更新紀錄：[GitHub Releases](https://github.com/robert820/sticky-migrator/releases/latest)
- 問題回報與建議：[GitHub Issues](https://github.com/robert820/sticky-migrator/issues)

## 授權與第三方聲明

- [LICENSE](LICENSE)
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
