<h1 align="center">Vienna Symphonic Library Vienna Instruments Pro - Matrix Sample Player on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-23a5d5?style=flat&labelColor=161b22" alt="Release v1.0"></p>
​
<p align="center"><i>Vienna Symphonic Library Vienna Instruments Pro - sample player, instrument matrix editor, cell crossfading, multi-timbral patch management</i></p>

<p align="center"><img src="./assets/cover.png" alt="Vienna Symphonic Library Vienna Instruments Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Click to Install</h2>

<p align="center">
  <a href="https://windlabs66.github.io/vienna-symphonic-library-vienna-instruments-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-cell crossfade curve editing in the Matrix Editor, with linear, exponential, and S-curve options saved to the preset.
* Fixed an audio dropout that occurred when switching between multi-timbral instances while the Performance tab was open.
* Improved sample streaming so that large cell banks load from SSD with lower peak memory use during patch changes.
* Removed the legacy preset browser filter for 32-bit libraries, which no longer appear in the scan results.
* Updated the bundled matrix template set to include revised string ensemble cells for the 2026 release.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Per-cell curve editing, dropout fix, lower memory streaming |
| 2026.1 | 2026-01-14 | Revised string ensemble cells, faster library scan, preset filter |
| 2025.4 | 2025-11-19 | Auto-save for matrix edits, MIDI mapping export, UI scaling fix |
| 2025.3 | 2025-09-02 | Multi-timbral patch recall, cell mute grouping, 64-bit cleanup |
| 2025.2 | 2025-06-25 | Crossfade latency reduced, manual matrix export, preset crash fix |

## Core features

* Custom instrument matrix editing with arbitrary rows, columns, and cell assignments per patch.
* Real-time cell crossfading driven by mod wheel, expression, or any assignable MIDI controller.
* Multi-timbral patch management across 16 MIDI channels within a single instance.
* Performance controls for velocity, dynamics, and speed that read directly from the sample mapping.
* Preset import and export as portable matrix files, including controller assignments.
* Library scanning and disk streaming for large sample collections stored on local drives.
* MIDI learn for cell switching, crossfade depth, and output routing.
* Standalone and plugin operation on 64-bit Windows.
​
## Migration from previous versions

Version 2026 changes how matrix crossfade curves are stored: curves are now written per cell instead of per matrix, and the old shared curve setting is applied to each cell on first open. Presets saved with a 2025 version load without loss, but any shared crossfade settings will appear duplicated across cells until you edit them. The 32-bit library filter is gone, and libraries that previously appeared only in that list are now ignored during scanning.

To upgrade, open your current version and export any presets you rely on as matrix files before installing. Then install 2026.2 over the existing installation, launch the standalone player once, and re-import the exported matrix files from the Preset menu. User settings remain in the same folder under your Windows user profile, so controller assignments carry over without a separate backup step.

## FAQ

### Why do my crossfade curves look different after opening a 2025 preset?

The 2026 release stores curves per cell, so the shared curve from the older preset is copied into every cell in the matrix. The sound is unchanged; adjust individual cells if you want distinct curves.

### Can I run more than one Vienna Instruments Pro instance in the same project?

Yes. Each instance holds its own matrix and multi-timbral setup, and the fix in 2026.2 keeps switching between instances from causing audio dropouts.

### How do I move a matrix to a different machine?

Export it as a matrix file from the Preset menu and copy the file over. Re-importing on the other machine restores cells and controller assignments.

### What happens to libraries that only showed up in the old 32-bit filter?

They are skipped during scanning. If a library is missing after upgrade, check that a 64-bit update of that library is installed and rescan.

## Notes

Vienna Symphonic Library, Vienna Instruments Pro, and related names are trademarks of Vienna Symphonic Library GmbH. This page describes the Windows release notes for the product; screenshots, libraries, and bundled content remain the property of their respective owners.

<!-- m:c9cdc13028 -->
