# KReader

KReader 1.0.0 — 极简电子书与漫画阅读器，支持 EPUB / AZW3 / MOBI / FB2 / PDF / TXT / Markdown / CBZ。

> 本仓库仅用于发布安装包与更新说明，**不包含源代码**。源代码为私有，保留所有权利。

## 下载

请到 [Releases](https://github.com/TSay7934/KReader-releases/releases/latest) 下载：

| 平台 | 文件 | 系统要求 |
| --- | --- | --- |
| Windows 10/11 x64 | `KReader_1.0.0_x64-setup.exe` | 需要 WebView2 运行时（Win11 自带，Win10 一般已安装） |
| Android 7.0+ | `KReader-1.0.0-universal.apk` | 含 arm64-v8a / armeabi-v7a / x86 / x86_64 |

## 安装

### Windows

1. 双击安装包。默认安装到当前用户目录，不需要管理员权限。
2. 安装包未做代码签名，首次运行可能出现 SmartScreen「Windows 已保护你的电脑」：点击「更多信息」→「仍要运行」。
3. 安装后会注册 epub / azw3 / mobi / fb2 / cbz 文件关联；双击书籍或「打开方式 → KReader」即可直接打开。

### Android

1. 允许对应来源安装未知应用后安装 APK。
2. 支持从微信、QQ、文件管理器通过「用其他应用打开」导入书籍。

## 校验

每个 Release 附带 `SHA256SUMS.txt`，下载后可核对：

```powershell
Get-FileHash .\KReader_1.0.0_x64-setup.exe -Algorithm SHA256
```

## 已知问题

- 未做代码签名，Windows SmartScreen 与部分国产安全软件可能提示或拦截。遇到拦截时，请把安装目录加入安全软件的信任区，或临时关闭实时防护后安装。
- CBR / CB7 / CBT 暂不支持。
- Android TV 暂不支持。

## 许可

专有软件，保留所有权利，详见 [LICENSE](LICENSE)。第三方开源组件许可见 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)。
