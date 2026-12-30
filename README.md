# CloneMyUSB

![Linux](https://img.shields.io/badge/Platform-Linux-FCC624?logo=linux&logoColor=black)
![GTK4](https://img.shields.io/badge/GUI-GTK4-3C8C40?logo=gtk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
[![Latest release](https://img.shields.io/github/v/release/pasadena076/clonemyusb)](https://github.com/pasadena076/clonemyusb/releases/latest)

A free Linux utility for **parallel USB cloning, batch formatting, disk image creation and multi-drive image restoration**. Built for Ubuntu with GTK4 and libadwaita.

![CloneMyUSB — One tool. Multiple USB drives.](res/CloneMyUSB_banner.png)

[![Download latest DEB](https://img.shields.io/badge/Download-Latest%20DEB-2476C4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/pasadena076/clonemyusb/releases/latest)
[![Donate on Boosty](https://img.shields.io/badge/Donate-Boosty-F15F2C?style=for-the-badge)](https://boosty.to/dena076/donate)

## Features

### Parallel Cloning

![Parallel cloning — one source, multiple destinations](res/feature-cloning.png)

- Clone one USB drive to multiple destinations simultaneously, bit for bit, without an intermediate image.
- Monitor individual progress, write speed, speed graphs and estimated remaining time.
- Optionally verify the copied data using SHA-256.
- Pause, resume or stop at safe I/O boundaries.
- Keep additional destination capacity unallocated (default) or create a separate **EMPTY (exFAT)** partition when supported.

### Batch Formatting

![Batch formatting — formatting presets and per-drive progress](res/feature-formatting.png)

- Format multiple USB drives using MBR or GPT and FAT32, NTFS, exFAT or ext4.
- Choose one of ten color-coded presets or manually select a partition table and filesystem.
- **Unallocated drive:** quickly remove the partition layout and recognizable whole-drive signatures without overwriting all data.
- **Zero fill:** overwrite all accessible sectors with zeros, leaving the drive unallocated. Individual progress, write speed and estimated remaining time are displayed during the operation.

<details>
<summary>View all 10 formatting presets</summary>

| Preset | Partition table | File system |
| --- | --- | --- |
| Older devices | MBR | FAT32 |
| UEFI | GPT | FAT32 |
| Windows Modern | GPT | NTFS |
| Windows Legacy | MBR | NTFS |
| Universal Modern | GPT | exFAT |
| Universal Legacy | MBR | exFAT |
| Linux Modern | GPT | ext4 |
| Linux Legacy | MBR | ext4 |
| Unallocated drive | — | — |
| Zero fill | — | — |

</details>

### Disk Images

![Disk images — image selection and restoration progress](res/feature-images.png)

- **Create Image:** save a full-device image in IMG, BIN or lossless compressed IMG.ZST format.
- **Restore from Image:** drag and drop an image and restore it to multiple compatible USB drives simultaneously.
- Monitor individual restore progress, write-speed graphs and estimated remaining time; optional SHA-256 verification.
- Remember the image storage location and chosen image format. Existing image files are not overwritten.
- Failed or disconnected destinations are reported separately; healthy destinations can continue. Incompatible drives remain visible with the reason they cannot be selected.
- Stop restoration safely at an I/O boundary, with elapsed stopping time and per-drive buffer-flush status.

### Drive Info and safety

- Automatic detection of USB flash drives, external SSDs and HDDs.
- View device capacity, model, serial number, partition table, filesystem and available negotiated link speed.
- The cloning source is opened read-only and excluded from formatting. System disks are shown as protected informational entries, not selectable targets.
- **Eject all** safely ejects eligible USB drives; busy or protected drives are not forced.
- Separate completion, cancellation and failure messages, with per-destination results for multi-drive operations.
- Local history of successful cloning, image creation and restoration operations, retained for seven days and clearable on demand.
- Standard and developer logs, interface scaling, four themes plus System mode, and English, Russian, Chinese and Japanese localization.

## Installation

Download the latest `.deb` package from [Releases](https://github.com/pasadena076/clonemyusb/releases/latest).

Open a terminal in the download folder. If it contains only one matching CloneMyUSB Debian package, install it with:

    sudo apt install ./CloneMyUSB_*.deb

If several versions are present, specify the exact filename of the package you want to install instead. Launch **CloneMyUSB** from your application menu or run `clonemyusb`.

## Important notes

- **Cloning, restoring, formatting and Zero fill destroy data on selected destination drives.** Check all selected devices before confirming, and never disconnect a drive during an operation.
- The destination must be at least as large as the original source device, regardless of compressed image size. IMG and BIN are equivalent raw whole-device formats. Restoring compressed images requires temporary space for the uncompressed image.
- Partitions are not shrunk or resized during cloning or restoration. Additional space can be left unallocated or used for an extra exFAT partition when supported.
- Quick formatting, unallocated mode and Zero fill are **not guaranteed secure erasure**. Zero fill writes the accessible logical sectors, not inaccessible flash-memory cells or remapped blocks.
- Formatting with a new filesystem currently requires 512-byte logical sectors and a device of at least 128 MiB. Unallocated and Zero fill also support 4096-byte logical sectors. FAT32 and MBR have additional size restrictions.
- A cancelled or failed write may leave a partially overwritten, unusable drive. Test new operations on noncritical media first.

## Feedback & Support

Found a bug or have an idea? [Open an issue](https://github.com/pasadena076/clonemyusb/issues) and include your Linux distribution, app version and relevant operation log (remove sensitive details before sharing).

Developed by [dena076](https://github.com/pasadena076) · [Telegram](https://t.me/dena076)

[Donate if you rich 😉 — Boosty](https://boosty.to/dena076/donate)
