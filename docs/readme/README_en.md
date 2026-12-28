<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="DEI 3C | Sticky Migrator" width="300" />
</a>

<h1>Sticky Migrator</h1>

<p>A single-file tool that moves the built-in Sticky Notes both ways between Windows 7 and Windows 11</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <a href="README_zh-CN.md">简体中文</a> ·
  <strong>English</strong>
</p>

<p>
  <a href="https://github.com/robert820/sticky-migrator/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/sticky-migrator?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%207--11-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> Sticky Migrator is closed-source freeware. This repository holds only documentation, Releases and Issues, with no source code. The project is under active development. See [LICENSE](../../LICENSE).

<p align="center"><img src="../../docs/assets/ui-main.png" alt="Sticky Migrator main window (sample notes)" width="640" /></p>

## Features

- Two-way `.stpkg` transfer between classic Sticky Notes (`.snt`) and the Windows 10 / 11 version (`plum.sqlite`).
- Moves note images both ways between Windows 10 / 11; when the target is classic Sticky Notes (`.snt`), images are saved to a folder and the path is shown.
- A restore point is created before every write, so you can roll back (including images added by that import).
- Merge with de-duplication, or replace all.
- One click closes Sticky Notes when it locks the data, then rescans.
- Keeps Traditional Chinese text and the six note colors.
- Traditional Chinese, Simplified Chinese and English, with light and dark modes.

## Download and verify

Get the latest version and release notes from [GitHub Releases](https://github.com/robert820/sticky-migrator/releases/latest).

| File | Size | VirusTotal |
| --- | --- | --- |
| [StickyMigrator-v1.0.1.exe](https://github.com/robert820/sticky-migrator/releases/latest) | `11.14 MB` (`11,685,376 bytes`) | [0/70](https://www.virustotal.com/gui/file/783b55b28ad090cc8eb5617f05828391e8f01e0cbe58fc8d9175984212541a7f) |

`StickyMigrator-v1.0.1.exe` is a single portable executable for 32-bit and 64-bit Windows.

<details><summary><strong>SHA-256 and verification command</strong></summary>

`783b55b28ad090cc8eb5617f05828391e8f01e0cbe58fc8d9175984212541a7f`

```powershell
certutil -hashfile StickyMigrator-v1.0.1.exe SHA256
```

[VirusTotal](https://www.virustotal.com/gui/file/783b55b28ad090cc8eb5617f05828391e8f01e0cbe58fc8d9175984212541a7f)

</details>

> The executable has no commercial EV code-signing certificate. VirusTotal scan (2026-12-28): 0/70 clean. Please compare the SHA-256 after downloading.

## Changelog

- **v1.0.1 (2026-12-28)**
  - Moved the Slint event loop into `win_compat::run_gui_thread()`, fixing the `0xC0000005` close crash caused by `YY_Thunks_for_Win7.obj` TLS teardown ordering on the main thread.
  - Built release profile with `opt-level = 2`, clearing the Microsoft Defender ML false positive (VirusTotal `0/70` clean).
  - Re-verified 2/2 `WM_CLOSE` cycles on `win10-x64` and `win7-32`: all exited with `0x00000000` and Event ID 1000 = `0`.

## Quick start

1. On the old PC, run `StickyMigrator-v1.0.1.exe`, tick the notes and export them as `.stpkg`.
2. Copy the `.stpkg` to the new PC, run the same program and open it on the Import page.
3. Close Sticky Notes, then start the safe import.

## System requirements

| Operating system | Test status | Notes |
| --- | --- | --- |
| Windows 11 64-bit | Verified on a real system (text notes) | Export on `Win8.1`, import into native `Win11` `plum.sqlite`, notes displayed, Microsoft account cloud sync; image transfer not yet verified |
| Windows 10 32-bit | Passed in a virtual machine (`v1.0.1` close stability PASS) | Imported image shows in native Sticky Notes, re-exported image is identical, rollback, update check; `v1.0.1` launch & close stability PASS |
| Windows 10 64-bit | Passed in a virtual machine (export not verified; `v1.0.1` close stability PASS) | Launching built-in Sticky Notes, safe close and rescan, imported image shows in native Sticky Notes, rollback; update check passed on an earlier build; `v1.0.1` re-verified on `win10-x64` (`0x00000000`, EV1000=0) |
| Windows 8.1 / 8 | Passed in virtual machines (`v1.0.1` close stability PASS) | 32-bit: `.snt` import and export, rollback; 64-bit: `.snt` import, closing Sticky Notes, rollback; `v1.0.1` launch & close stability PASS |
| Windows 7 SP1 | Passed in virtual machines (`v1.0.1` close stability PASS) | `.snt` import and export, rollback, image-saved notice, launching built-in Sticky Notes; `v1.0.1` re-verified on `win7-32` (`0x00000000`, EV1000=0); the update check may fail without TLS 1.2 or current root certificates, so download from Releases |

`v1.0.1` (`783b55b2`) resolves the `0xC0000005` window-close crash seen on `v1.0.0` (`c658bd9c`). Core migration tests across systems were completed on earlier builds.

## FAQ

<details>
<summary>Windows SmartScreen says it protected your PC. What now?</summary>

Confirm the SHA-256 matches the value above, then choose "More info" and "Run anyway".

</details>

<details>
<summary>What if I am signed in with a Microsoft account?</summary>

Cloud sync may bring synced notes back, overwriting or duplicating the import.

</details>

<details>
<summary>What does the app use the network for?</summary>

Only to check GitHub for new versions (automatic checks can be turned off in Settings). Notes are processed locally and are not uploaded.

</details>

## Support

- DEI 3C blog: [blog.dei3c.com](https://blog.dei3c.com/)
- Downloads and release notes: [GitHub Releases](https://github.com/robert820/sticky-migrator/releases/latest)
- Bug reports and suggestions: [GitHub Issues](https://github.com/robert820/sticky-migrator/issues)

## License and third-party notices

- [LICENSE](../../LICENSE)
- [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
