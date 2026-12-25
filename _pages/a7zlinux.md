---
layout: single
title: "A7zLinux: the 7-Zip File Manager on Linux"
seo_title: "A7zLinux: 7-Zip GUI for Linux (Ubuntu, Debian, Fedora, Arch)"
description: "A7zLinux runs the 7-Zip File Manager natively on Linux, without Wine. Install the 7-Zip GUI on Ubuntu and Debian with APT, or on Fedora, Arch Linux and openSUSE."
permalink: /a7zlinux/
author_profile: true
---

A7zLinux is the graphical 7-Zip File Manager, running natively on Linux without Wine. The original 7-Zip 26.06 file manager and dialogs are compiled from their own source code, on top of a small Win32-compatible layer written with Qt 6.

[Source code on GitHub](https://github.com/richardyusan/a7zlinux){: .btn} [Download the latest release](https://github.com/richardyusan/a7zlinux/releases/latest){: .btn}

![A7zLinux showing a folder with 7z, ZIP and ISO files, in the theme of the Linux desktop](/images/a7zlinux/file-manager-native.png){: width="1001" height="620"}

## Features

- Create 7z, ZIP, TAR, GZIP, BZIP2, XZ and WIM archives.
- Open RAR, ISO, DEB, RPM, CAB, DMG, ZSTD and many other formats.
- Browse and edit files inside archives as if they were folders.
- Set compression level, dictionary, volumes and AES-256 encryption.
- Add or extract from the right-click menu in GNOME Files.
- Use the theme of your desktop, with dark mode, or a Windows-style theme.

![Add to Archive dialog of A7zLinux with the Windows-style theme](/images/a7zlinux/add.png){: width="626" height="567"}

## Install on Ubuntu and Debian

For Ubuntu 22.04 or later, Debian 12 or later, and systems based on them, such as Linux Mint 21. Packages are available for amd64 and arm64.

```sh
sudo install -d -m 0755 /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/a7zlinux.asc https://github.com/richardyusan/a7zlinux/releases/latest/download/a7zlinux.asc
sudo tee /etc/apt/sources.list.d/a7zlinux.sources << 'END'
Types: deb
URIs: https://github.com/richardyusan/a7zlinux/releases/latest/download/
Suites: ./
Signed-By: /etc/apt/keyrings/a7zlinux.asc
END
sudo apt update
sudo apt install a7zlinux
```

Then open **7-Zip File Manager** from the applications menu, or run `7zFM`. Updates arrive with the other updates of your system.

## Install on Fedora, Arch Linux and openSUSE

Use the `.tgz` package. The [install guide](https://github.com/richardyusan/a7zlinux#other-distributions-the-tgz-package) lists the Qt 6 packages that each distribution needs.

## Known limits

- In Wayland sessions the program runs through XWayland.
- The package has no terminal-only `7z` command. Install `7zip` from your distribution for that.
- The port is new. Please [report problems on GitHub](https://github.com/richardyusan/a7zlinux/issues).

## License

A7zLinux is free software under the GNU LGPL 2.1 or later, with the unRAR restriction for the RAR code. 7-Zip is copyright Igor Pavlov. This is an unofficial port, not made or supported by the author of 7-Zip.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "A7zLinux",
  "description": "Unofficial native Linux port of the 7-Zip File Manager, built with Qt 6.",
  "applicationCategory": "UtilitiesApplication",
  "operatingSystem": "Linux",
  "url": "https://richardyusan.github.io/a7zlinux/",
  "downloadUrl": "https://github.com/richardyusan/a7zlinux/releases/latest",
  "screenshot": "https://richardyusan.github.io/images/a7zlinux/file-manager-native.png",
  "license": "https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html",
  "isAccessibleForFree": true,
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "USD" }
}
</script>
