# EasyFlash

Create bootable USB drives from ISO images on Linux. Built with Tauri 2, Rust, React and TypeScript.

> **Beta.** Writing **erases the whole USB drive**. Check the drive name and size before you confirm.

## Features
- Detects removable USB drives and shows live write activity.
- Linux images: direct copy, with optional read-back verification.
- Windows installer images: FAT32, large `install.wim` splitting, UEFI boot, and BIOS boot with MBR.
- Write history and a diagnostic log.

## Status
On one PC, Ubuntu booted through UEFI and BIOS, and Windows setup started through UEFI, UEFI CSM, BIOS (MBR), and GPT. Each path passed two runs. Results on other computers are not confirmed; cancellation, removal during writing, and clean-system installation still need testing. See [testing](docs/TESTING.md).

## Limitations
- Images without a raw disk boot record use the Windows installer path, which checks for Windows installer files before writing.
- Compressed images and `.dmg` files are not supported.
- Secure Boot may block some Linux images.
- Booting is confirmed on one PC only. See [testing](docs/TESTING.md).

## Install
Download the `.deb` from the Releases page (see [INSTALL.md](INSTALL.md)), then:

    sudo apt install ./<downloaded-file>.deb

## Build from source
Requires Ubuntu or Debian, Node.js 20+ and Rust ([rustup](https://rustup.rs)).

    sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file libssl-dev libxdo-dev libayatana-appindicator3-dev librsvg2-dev
    sudo apt install udisks2 pkexec wimtools dosfstools fdisk grub-pc-bin grub2-common
    npm install
    npm run tauri dev                      # development
    npm run tauri build -- --bundles deb   # installer

## Documentation
[Architecture](docs/ARCHITECTURE.md) · [Testing](docs/TESTING.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md)

## License
Free for noncommercial use under [PolyForm Noncommercial 1.0.0](LICENSE). Guides, videos and forum posts are welcome. Selling EasyFlash needs my written permission.
