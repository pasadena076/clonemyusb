# CloneMyUSB

![Linux](https://img.shields.io/badge/Platform-Linux-FCC624?logo=linux&logoColor=black)
![GTK4](https://img.shields.io/badge/GUI-GTK4-3C8C40?logo=gtk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)

A free, lightweight Linux utility for cloning one USB drive to multiple destinations and formatting multiple drives in one click.

![CloneMyUSB — USB cloning and batch formatting](assets/banner3.png)

[![Download latest DEB](https://img.shields.io/badge/Download-Latest%20DEB-2476C4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/pasadena076/clonemyusb/releases/latest)
[![Donate on Boosty](https://img.shields.io/badge/Donate-Boosty-F15F2C?style=for-the-badge)](https://boosty.to/dena076/donate)

## Features

- **Parallel cloning** — byte-for-byte copies, without an intermediate disk image.
- **Batch formatting** — MBR/GPT, FAT32/NTFS/exFAT, color-coded presets and an unallocated drive option.
- **Live progress** — per-drive write speed, graphs, pause and resume.
- **Optional SHA-256 verification** — verify copied data after cloning.
- **Source protection** — the selected source is opened read-only for cloning and excluded from formatting.
- **Flexible extra space** — leave unused target capacity unallocated or create an additional exFAT volume when supported.
- **Drive Info** — USB link speed, capacity, serial numbers and other available device details.

Automatic USB detection, operation logs, four themes and four interface languages: English, Russian, Chinese and Japanese.

## Screenshots

|           Cloning🐥🐥🐥🐥            |                  Formatting❌🐥                   |             Drive Info🐔              |
| :----------------------------------: | :----------------------------------------------: | :-----------------------------------: |
| ![Parallel cloning](res/scr1.png) | ![Batch formatting and presets](res/scr4.png) | ![Drive information](res/scr3.png) |

## Installation

Built for Ubuntu with GTK4. Download the latest `.deb` package from [Releases](../../releases/latest) and install it (adjust the filename to your version):

```bash
sudo apt install ./CloneMyUSB_0.1.21.deb
```

Launch **CloneMyUSB** from your application menu.

> **Warning:** Cloning and formatting overwrite data on selected destination drives. Check your selection carefully. Targets must be at least as large as the source for cloning. Quick formatting is not secure erasure.

## Feedback & Support

Found a bug or have an idea? [Open an issue](../../issues) with your Linux distribution, app version and relevant operation log (remove sensitive details).

Developed by [dena076](https://github.com/pasadena076) · [Telegram](https://t.me/dena076)

[Donate if you rich 😉 — Boosty](https://boosty.to/dena076/donate)
