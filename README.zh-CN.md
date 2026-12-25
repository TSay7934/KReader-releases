# KReader

[English](README.md) · **简体中文**

KReader 是一款适用于 Windows、Linux 和 Android 的本地阅读器。可离线阅读电子书、PDF 和漫画，无需注册，无广告。

**[下载稳定版](https://github.com/TSay7934/KReader-releases/releases/latest)** · [版本记录](https://github.com/TSay7934/KReader-releases/releases) · [备份与迁移](#备份与迁移) · [反馈问题](https://github.com/TSay7934/KReader-releases/issues)

![Linux 桌面端与 Android 手机以衬线字体展示《白鲸》第一章的 Nagato Violet 明暗主题](assets/reading.gif)

## 安装

从[发布页](https://github.com/TSay7934/KReader-releases/releases)下载对应的安装包。升级前请先[备份阅读进度与设置](#备份与迁移)。

| 平台 | 安装包 |
| --- | --- |
| Windows x64 | 运行 `.exe` 安装程序 |
| Debian / Ubuntu x64 | 使用系统软件安装工具打开 `.deb` |
| Android | 在手机或平板上打开 `.apk` |

安装后，在书库中选择 **导入书籍**。桌面端也可以将文件直接拖入窗口。

## 支持的格式

| 格式 | 阅读方式 |
| --- | --- |
| EPUB、AZW3、MOBI、FB2 | 保留原书排版，或自定义字体、行距和页边距；EPUB、MOBI 也支持切换为漫画模式呈现 |
| TXT、Markdown | 翻页或连续滚动，TXT 支持切换编码 |
| PDF | 按原始版面单页阅读或连续滚动，也可切换为漫画模式呈现 |
| CBZ | 单页、双页或条漫模式，可调整跨页 |

![Linux 实拍轮播，依次展示《小尼莫》漫画、海克尔水母图版、《傲慢与偏见》的放大首字母和《白鲸》的双栏排版](assets/formats.gif)

## 阅读与书架

- **阅读设置**　点击正文中央打开工具栏。可调整配色、字号和字体回退顺序。启用「为此图书启用单独设置」后，调整只对当前书籍生效。
- **继续阅读**　从书库重新打开一本书，回到上次阅读的位置。
- **编辑书架**　长按书封进入编辑模式，或选中书籍卡片后按 `E`。拖动自定义书架标签可调整顺序。
- **移出与删除**　从自定义书架移出会保留书籍和进度。从书库删除时，每本书有独立的 5 秒撤销期。「全部撤销」可恢复仍在倒计时的书籍。

<p align="center">
  <img src="assets/library-switch.gif" width="31%" alt="Android 书库的 Obsidian Klein 明暗外观">
</p>

## 备份与迁移

在书库的 **设置 → 备份与恢复** 中导出 JSON 文件。**备份不含书籍和字体文件**，请另存原件。

换机时，先在新设备上导入原书并添加字体，再恢复 JSON 备份。检查恢复报告、书架、阅读位置和单书设置，确认无误后再清理旧设备。

## 反馈与许可

[提交问题](https://github.com/TSay7934/KReader-releases/issues)时，请附上应用版本、操作系统、文件格式和复现步骤。截图请遮住私人书目和文件路径。

KReader 是专有软件，个人非商业用途可免费使用。

[许可协议](LICENSE) · [第三方声明](THIRD-PARTY-NOTICES.txt) · [截图与书目来源](assets/credits.md)
