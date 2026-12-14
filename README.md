# Meno

极致轻量、以纯 Rust 为核心打造的 macOS 原生访达（Finder）右键 **「新建文件」** 工具。

为习惯 Windows 右键新建体验的 macOS 用户而生：在访达任意本地可写目录空白处右键，一键新建 `.txt`、`.md`、`.docx`、`.xlsx`、`.pptx` 及你本机已安装软件支持的任意文档；关闭设置窗口后主程序零常驻退出，仅由事件驱动的访达扩展按需响应——静置 `0%` CPU、扩展内存仅约 **7 MB**、零辅助功能权限、零网络遥测。

![Meno 访达右键「新建文件」二级菜单](screenshots/01-finder-context-menu.jpg)

## 核心亮点

- **零常驻主程序 + 超轻访达扩展**：Rust 核心与 Objective-C Finder Sync 桥接（无 Electron、无 WebView、无 Swift 运行时）。设置窗口关闭即彻底退出，无需辅助功能权限、无后台常驻进程，仅原生 `FIFinderSync` 扩展在访达右键时按需工作，空闲 `0%` CPU、常驻仅约 **7 MB**。
- **自动扫描本机已装软件**：智能扫描 `/Applications`、`~/Applications` 与 `/System/Applications`，自动识别已安装应用可编辑的文档格式（如 WPS Office、Microsoft Office、VS Code、文本编辑等）并整理友好软件名；默认清爽勾选 `.txt` / `.md` / `.docx` / `.xlsx` / `.pptx`，其余类型随时一键启用。
- **纯 Rust 原生合规 Office 模板**：内置零依赖纯 Rust ZIP 打包器，新建的 `.docx` / `.xlsx` / `.pptx` 均为符合 OOXML 规范的完整空白压缩文档，WPS Office、Microsoft Office、Pages / Numbers / Keynote 均可直接无报错打开；同时支持导入任意本地文件作为自定义模板。
- **贴合习惯的布局与命名风格**：
  - 支持在 **折叠「新建文件 ▶」二级菜单**（默认，不污染访达右键）与 **平铺一级菜单** 之间实时切换；
  - 支持 **macOS 风格**（`未命名.txt`、`未命名 2.txt`）与 **Windows 风格**（`新建文本文档.txt`、`新建文本文档 (2).txt`）自动防重名；
  - 修改配置后通过分布式通知即时热同步至访达扩展，无需重启访达。
- **支持访达顶栏快捷按钮与智能检测提示**：内置访达顶部工具栏「新建文件」原生按钮（在任意访达窗口均可直接点击，不受 iCloud 同步限制）；若检测到系统开启了 iCloud 桌面同步，设置页会自动给出清晰说明。
- **内置 Ed25519 签名原生自动更新**：默认关闭自动联网检查（可在设置中按需开启每日检查），菜单栏与设置页支持手动「检查更新…」，全程校验 SHA-256 与 Ed25519 签名，支持原子替换升级。

## 界面预览

### 原生 macOS 通用设置与实时菜单预览

打开 Meno 即可进入贴近系统设置质感的双栏原生窗口：上方提供「折叠到二级菜单 / 一级菜单平铺」实时缩略预览卡（自动同步你已启用的前 3 项文件类型与真实系统图标），下方可一键切换 macOS / Windows 命名风格与生效目录范围，底部实时反馈访达扩展运行状态。

![Meno 通用设置与实时菜单预览](screenshots/02-general-settings.jpg)

### 智能文件类型扫描、搜索与自定义模板

自动汇聚本机已安装软件支持的文档类型，支持关键词即时检索（`⌘F`）、按「全部 / 已启用 / 自定义」筛选、悬停快捷上下排序与删除，点击右上角 `+` 可通过原生 Sheet 面板添加任意扩展名与自定义模板文件，修改即刻同步至访达右键。

![Meno 文件类型管理列表](screenshots/03-file-types-manager.jpg)

### 关于与原生 Ed25519 自动更新

统一 MistRipple 液态玻璃视觉风格，清晰展示当前版本、构建号、架构与安装来源（独立安装包 / Homebrew Cask）。支持一键手动检查更新、按需开启每日静默检查、直达系统扩展设置以及一键复制版本诊断信息。

![Meno 关于与原生自动更新](screenshots/04-about-and-updates.jpg)

## 安装与升级

**macOS 13 及以上 · Apple Silicon 和 Intel**

[下载 Meno 0.3.4 通用安装包](https://github.com/MistRipple/meno-releases/releases/download/v0.3.4/Meno-v0.3.4-universal.dmg) · [版本说明与校验和](https://github.com/MistRipple/meno-releases/releases/tag/v0.3.4) · [查看最新版](https://github.com/MistRipple/meno-releases/releases/latest)

两种芯片共用一个 Universal 2 安装包，macOS 会自动选择原生版本。打开 DMG，将 `Meno.app` 拖入「应用程序」。从旧版 arm64 安装包首次升级时，请先退出应用，再使用新版 DMG 或 Homebrew。此版本使用 MistRipple 自签名，未经 Apple 公证。macOS 可能限制首次启动。

**使用 Homebrew 安装**

```bash
brew tap MistRipple/tap
brew trust --cask mistripple/tap/meno
brew install --cask mistripple/tap/meno
```

升级用 `brew upgrade --cask mistripple/tap/meno`，卸载用 `brew uninstall --cask mistripple/tap/meno`。

## 常用快捷键与交互

| 操作 | 快捷键 / 交互 |
| :--- | :--- |
| 切换「通用 / 文件类型 / 关于与更新」 | `⌘1` / `⌘2` / `⌘3` |
| 快速搜索文件类型 | `⌘F` |
| 添加自定义文件类型 / 模板 | `⌘N` |
| 重新扫描本机已安装软件 | `⌘R` |
| 访达右键新建文件 | 在本地桌面或任意可写文件夹空白处右键 → **新建文件** |
| 访达顶栏快捷新建（iCloud 目录亦可用） | 访达窗口顶栏右键「自定义工具栏…」，拖入 **新建文件** 按钮即可点击直达 |
| 关闭设置并释放主程序内存 | `⌘W` 或关闭窗口（访达扩展继续按需工作） |

## 常见问题

- **更新后右键菜单不见了？**
  从「应用程序」打开新版 Meno，检查访达扩展状态并按提示在系统设置中启用。
- **访达本地文件夹有「新建文件」，但桌面右键没有？**
  若你开启了 **系统设置 → Apple 账户 → iCloud → 云盘 → 桌面与文稿文件夹** 同步，**macOS 14 及以上版本会在系统层屏蔽所有第三方访达扩展在 iCloud 同步的桌面与文稿中显示右键菜单**。为保持零常驻、零辅助功能权限的纯净体验，Meno 不会常驻拦截全局鼠标事件；你可以：
  1. 在本地目录（如「下载」或自定义本地文件夹）直接使用右键新建；
  2. 在任意访达窗口顶部工具栏右键「自定义工具栏…」，添加 **「新建文件」** 按钮（iCloud 桌面/文稿目录同样可用）；
  3. 若希望在桌面直接右键新建，可在系统 iCloud 云盘设置中关闭「桌面与文稿文件夹」同步。
- **未开 iCloud 桌面同步，但启用扩展后桌面右键仍未立刻出现？**
  macOS 访达的桌面画布有时不会立刻附着新启用的扩展：请先确认「系统设置 → 通用 → 登录项与扩展 → 访达扩展」已勾选「Meno 新建文件」，然后按住 `Option` 右键程序坞（Dock）里的「访达」图标选择 **重新开启**，桌面右键菜单会立即生效。

## 问题反馈与建议

欢迎直接在本仓库提交 [Issue](https://github.com/MistRipple/meno-releases/issues/new/choose) 反馈 Bug 或提出体验建议！

---

## English

Create documents from Finder using built-in or custom templates. Open Meno to configure file types and enable its Finder extension.

### Installation

[Download Meno 0.3.4 for macOS](https://github.com/MistRipple/meno-releases/releases/download/v0.3.4/Meno-v0.3.4-universal.dmg) · [Release notes and checksums](https://github.com/MistRipple/meno-releases/releases/tag/v0.3.4) · [Latest release](https://github.com/MistRipple/meno-releases/releases/latest)

The Universal 2 DMG runs natively on Apple Silicon and Intel Macs with macOS 13 or later. Open the disk image and drag `Meno.app` to Applications. To upgrade from the arm64-only version, quit the app and use the new DMG or Homebrew. This release is self-signed by MistRipple and has not been notarized by Apple. macOS may restrict first launch.

```bash
brew tap MistRipple/tap
brew trust --cask mistripple/tap/meno
brew install --cask mistripple/tap/meno
```

To upgrade, run `brew upgrade --cask mistripple/tap/meno`. To uninstall, run `brew uninstall --cask mistripple/tap/meno`.
