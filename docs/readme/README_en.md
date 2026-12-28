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
| [StickyMigrator-v1.0.0.exe](https://github.com/robert820/sticky-migrator/releases/latest) | `8.32 MB` | [0/59](https://www.virustotal.com/gui/file/c658bd9c7324ef356570d94e2e0d7d091fe6f2b6bf5588b6069a9144a5ba1b1b) |

`StickyMigrator-v1.0.0.exe` is a single portable executable for 32-bit and 64-bit Windows.

<details><summary><strong>SHA-256 and verification command</strong></summary>

`c658bd9c7324ef356570d94e2e0d7d091fe6f2b6bf5588b6069a9144a5ba1b1b`

```powershell
certutil -hashfile StickyMigrator-v1.0.0.exe SHA256
```

[VirusTotal](https://www.virustotal.com/gui/file/c658bd9c7324ef356570d94e2e0d7d091fe6f2b6bf5588b6069a9144a5ba1b1b)

</details>

> The executable has no commercial EV code-signing certificate, so some antivirus tools may raise heuristic false positives. Compare the SHA-256 after downloading.

## Quick start

1. On the old PC, run `StickyMigrator-v1.0.0.exe`, tick the notes and export them as `.stpkg`.
2. Copy the `.stpkg` to the new PC, run the same program and open it on the Import page.
3. Close Sticky Notes, then start the safe import.

## System requirements

| Operating system | Test status | Notes |
| --- | --- | --- |
| Windows 11 64-bit | Verified on a real system (text notes) | Export on `Win8.1`, import into native `Win11` `plum.sqlite`, notes displayed, Microsoft account cloud sync; image transfer not yet verified |
| Windows 10 32-bit | Passed in a virtual machine | Imported image shows in native Sticky Notes, re-exported image is identical, rollback, update check |
| Windows 10 64-bit | Passed in a virtual machine (export not verified) | Launching built-in Sticky Notes, safe close and rescan, imported image shows in native Sticky Notes, rollback; update check passed on an earlier build |
| Windows 8.1 / 8 | Passed in virtual machines | 32-bit: `.snt` import and export, rollback; 64-bit: `.snt` import, closing Sticky Notes, rollback |
| Windows 7 SP1 | Passed in virtual machines | `.snt` import and export, rollback, image-saved notice, launching built-in Sticky Notes; the update check may fail without TLS 1.2 or current root certificates, so download from Releases |

The current release file (`c658bd9c`) fixes native Sticky Notes hanging on loading after a gray note was imported. After this fix only Windows 10 64-bit was retested in a virtual machine; items for other systems were completed on earlier v1.0.0 builds. **Known issue (2026-12-28 VM audit)**: Closing the window on Win10 / 8.1 / 8 (64/32-bit) and Win7 SP1 (32-bit) triggers `0xC0000005` (tracked for fix; migration operations are unaffected).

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
