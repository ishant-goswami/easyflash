# EasyFlash

Create bootable USB drives from ISO images on Linux. Built with Tauri 2, Rust, React, and TypeScript.

> **Beta:** writing erases the selected USB drive. Check its name and size, and back up its contents before you confirm.

## Features

- Detects removable USB drives and shows live write progress.
- Writes Linux images directly, with optional read-back verification.
- Creates Windows installer drives with FAT32 formatting, large `install.wim` splitting, and BIOS/UEFI options.
- Keeps local write history and a diagnostic log. The log may include the selected image path.

## Testing status

On one PC, Ubuntu booted through UEFI and BIOS, and Windows setup started through UEFI, UEFI CSM, BIOS (MBR), and GPT. Each path passed two runs. Other computers are not confirmed. Cancel during writing, drive removal during writing, and clean-system installation remain untested.

## Limitations

- Images without a raw disk boot record use the Windows installer path, which checks for Windows installer files before writing.
- Compressed images and `.dmg` files are not supported.
- Secure Boot may block some Linux images.

## Download and install

### ⬇️ [Download EasyFlash 2.0.0 (.deb)](https://github.com/ishant-goswami/easyflash/releases/download/v2.0.0-beta.1/EasyFlash_2.0.0_amd64.deb)

After downloading, install it from the Downloads folder:

```bash
sudo apt install ~/Downloads/EasyFlash_2.0.0_amd64.deb
```

If your browser saved the file somewhere else, replace `~/Downloads/` with that folder's path.

## Clone the repository

Cloning only downloads the repository files; it does not download or install the app. To clone the repository:

```bash
git clone https://github.com/ishant-goswami/easyflash.git
```

To get the app, download and install the `.deb` from the link above.

## License

EasyFlash is available for noncommercial use under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/), with additional permission for guides, videos, and forum posts, including ad-supported posts. Selling EasyFlash or including it in a paid product or service requires written permission.
