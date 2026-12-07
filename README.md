# GR Repacker v2.1

**GR Repacker**, developed by **GR Studios AI LLC**, is a Windows toolkit for compressing files and packaging games, software, music, and movies for distribution.

The project includes compression tools, installer resources, repack verification utilities, media tools, and additional resources to help create and customize repacks.

## What's Included

| Component | Repository Location | Description |
|---|---|---|
| **GR Repacker Compiler** | `Compiler` | Compiler resources used by the repacking project. |
| **GR Studios AI Compressor** | `Compressors\GRCompressor` | Compress files using FreeArc presets and verify completed archives. |
| **Offline Inno Setup Scripts** | `Iss` | Installer scripts and supporting resources for creating offline installers. |
| **Custom Game Launcher** | `Extra tools\GameLauncher` | Provides packaged games with a customized launch screen. |
| **GR Catgirl Media Player** | `Extra tools\MediaPlayer` | Plays music and videos with playlists, fullscreen playback, shuffle, repeat, an equalizer, and audio visualizers. |
| **GR Repack Changelog Builder** | `Extra tools\GR Repack Changelog Builder` | Creates and organizes changelog information for repack releases. |
| **Goes In Repack Utilities** | `Extra tools\Goes In Repack` | Contains supporting repack files, MD5 checksum verification tools, QuickSFV configuration, and pre-installation BIN verification resources. |
| **QuickSFV Utilities** | `Extra tools\Quicksfc` | Contains additional QuickSFV-related utilities and download shortcuts. |
| **WebTools Shortcuts** | `Extra tools\WebTools Shortcuts` | Provides shortcuts to online tools for image resizing, file conversion, and photo editing. |

## Additional Web Tools

The `Extra tools\WebTools Shortcuts` directory contains shortcuts to the following online services:

| Tool | Description |
|---|---|
| **Image Resizer - Easily Resize Images Online for FREE** | Resize images online. |
| **CloudConvert** | Convert files between supported formats online. |
| **Pixlr Express - AI Photo Editor** | Edit images online using photo-editing and AI-powered tools. |

These shortcuts provide access to external websites. Internet access is required to use their online services. They are not standalone applications included with GR Repacker.

## Important: Changelog Required

**You must create or update the changelog for every repack you distribute.**

The repository includes the **GR Repack Changelog Builder**, located in:

`Extra tools\GR Repack Changelog Builder`

The generated changelog output is intended for the `Output` directory in your repack installation.

Example location:

`Your Drive Letter Goes Here:\Your Directory Goes Here\Repaker v2.1\Output`

Replace the example drive letter and directory with your actual installation location.

Before distributing your repack:

1. Open the GR Repack Changelog Builder.
2. Enter the correct information for your repack.
3. Generate or update the changelog.
4. Place the resulting changelog in the appropriate `Output` directory.
5. Verify that the changelog accurately describes the changes and updates included in your release.

Do not distribute a repack with an outdated or inaccurate changelog.

## Repack Verification

The `Extra tools\Goes In Repack` directory includes resources for verifying repack files before installation.

Its contents include:

- MD5 checksum generation and verification resources.
- QuickSFV configuration.
- `Verify BIN files before installation.bat` for launching pre-installation BIN verification.
- Supporting redistributable resources.

Refer to the README inside `Extra tools\Goes In Repack` for instructions on configuring the BAT file, updating `QuickSFV.ini`, generating MD5 hashes, and preparing checksum paths for your repack.

**Important:** Always generate fresh checksums after modifying files and test verification before distributing your repack.

## Planned Features

- **Online Installer Support:** Allow installers to download required package files during setup.

## Extras

### Third-Party Software and License Information

GR Repacker includes third-party software and components. Each component remains subject to its applicable license and copyright notices.

Please refer to the individual `LICENSE` files and notices distributed with the respective components for their complete terms.

**Inno Setup**

Copyright notices include:

Copyright (c) 1997–2018 Jordan Russell. All rights reserved.

Portions Copyright (c) 2000–2018 Martijn Laan. All rights reserved.

**QuickSFV**

Copyright notice supplied with the project:

Copyright (c) 2008 quicksfv@hotmail.com

**Notepad++**

Copyright notice supplied with the project:

Copyright (c) 2020 Don HO.

- [Notepad++ License Information](https://npp-user-manual.org/docs/license/)
- [Notepad++ Author](https://notepad-plus-plus.org/author/)

### External Web Services

The WebTools Shortcuts directory contains links to third-party websites. These services are independently operated and are not owned or maintained by GR Studios AI LLC.

Their availability, features, terms, and privacy policies are controlled by their respective providers.

## User Agreement

### 1. Donationware

GR Repacker is distributed as donationware. You may copy and share the application with others.

**Restrictions:** You may not sell or rent GR Repacker, or modify its application code, under the terms of this agreement.

These restrictions apply to GR Repacker itself and do not replace or override the licenses of third-party components included with the project.

## Credits

Developed and maintained by **GR Studios AI LLC**.

*Where Imagination Meets Intelligence.*
