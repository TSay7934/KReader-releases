# KReader

**English** · [简体中文](README.zh-CN.md)

KReader is an offline reader for ebooks, PDFs, and comics on Windows, Linux, and Android. Read your own files without an account or ads.

**[Download the stable release](https://github.com/TSay7934/KReader-releases/releases/latest)** · [Release notes](https://github.com/TSay7934/KReader-releases/releases) · [Backup and migration](#backup-and-migration) · [Report an issue](https://github.com/TSay7934/KReader-releases/issues)

![Linux desktop and Android phone showing the first chapter of Moby Dick in the Nagato Violet light and dark themes with serif text](assets/reading.gif)

## Installation

Choose a package from [Releases](https://github.com/TSay7934/KReader-releases/releases). If you’re upgrading, [back up your progress and settings](#backup-and-migration) first.

| Platform | Package |
| --- | --- |
| Windows x64 | Run the `.exe` installer. |
| Debian / Ubuntu x64 | Open the `.deb` file with your system’s package installer. |
| Android | Open the `.apk` on your phone or tablet. |

Select **Import books** (导入书籍) in the library. On desktop, you can also drag files into the window.

## Supported formats

| Format | Reading options |
| --- | --- |
| EPUB, AZW3, MOBI, FB2 | Keep the publisher’s layout or adjust fonts, line spacing, and margins. EPUB and MOBI can also be viewed in comic mode. |
| TXT, Markdown | Turn pages or scroll continuously. Switch encodings for TXT files. |
| PDF | Read one page at a time, scroll through the original pages, or switch to comic mode. |
| CBZ | Choose single pages, two-page spreads, or vertical scrolling. Adjust spread alignment. |

![Linux screenshots of Little Nemo, Haeckel’s jellyfish plate, the enlarged initial in Pride and Prejudice, and Moby Dick in two columns](assets/formats.gif)

## Reading and library

- **Reading preferences.** Tap the center of the page to open the toolbar. Choose a theme, adjust text size, or reorder fallback fonts. Enable per-book settings to keep changes local to one book.
- **Resume reading.** Reopen a book from the library to pick up where you left off.
- **Organize shelves.** Long-press a cover or focus a book and press `E` to enter edit mode. Drag custom shelf tabs to reorder them.
- **Remove or delete.** Removing a book from a shelf keeps the book and your progress. Deleting it from the library starts a separate five-second undo window for that book. **Undo all** restores every book whose window is still open.

<p align="center">
  <img src="assets/library-switch.gif" width="31%" alt="Light and dark Android library in the Obsidian Klein theme">
</p>

## Backup and migration

In the library, open **Settings → Backup and restore** (备份与恢复) and export a JSON file. **Books and font files are not included.** Keep separate copies of the originals.

On the new device, import the same books and add your fonts before restoring the JSON backup. Check the restore report, shelves, reading positions, and per-book settings before removing anything from the old device.

## Support and license

When [reporting an issue](https://github.com/TSay7934/KReader-releases/issues), include the app version, operating system, file format, and steps to reproduce it. Hide private titles and file paths in screenshots.

KReader is proprietary software, free for personal, non-commercial use.

[License](LICENSE) · [Third-party notices](THIRD-PARTY-NOTICES.txt) · [Screenshot credits](assets/credits.md)
