# Meno

极致轻量、以纯 Rust 为核心打造的 macOS 原生访达（Finder）右键 **「新建文件」** 工具。

为习惯 Windows 右键新建体验的 macOS 用户而生：在访达任意可写目录空白处右键，一键新建 `.txt`、`.md`、`.docx`、`.xlsx`、`.pptx` 及你本机已安装软件支持的任意文档，并自动选中新建文件；关闭设置窗口后主程序零常驻退出，仅由事件驱动的访达扩展按需响应——静置 `0%` CPU、扩展内存仅约 **7 MB**、零网络遥测。

![Meno 访达右键「新建文件」二级菜单](screenshots/01-finder-context-menu.jpg)

## 核心亮点

- **零常驻主程序 + 超轻访达扩展**：主程序约 944 KB、扩展约 476 KB，仅链接极简系统核心框架（无 Electron、无 WebView、无 Swift 运行时）。设置窗口关闭即彻底退出，仅原生 `FIFinderSync` 扩展在访达右键时按需工作，空闲 `0%` CPU、常驻仅约 **7 MB**。
- **自动扫描本机已装软件**：智能扫描 `/Applications`、`~/Applications` 与 `/System/Applications`，自动识别已安装应用可编辑的文档格式（如 WPS Office、Microsoft Office、VS Code、文本编辑等）并整理友好软件名；默认清爽勾选 `.txt` / `.md` / `.docx` / `.xlsx` / `.pptx`，其余类型随时一键启用。
- **纯 Rust 原生合规 Office 模板**：内置零依赖纯 Rust ZIP 打包器，新建的 `.docx` / `.xlsx` / `.pptx` 均为符合 OOXML 规范的完整空白压缩文档，WPS Office、Microsoft Office、Pages / Numbers / Keynote 均可直接无报错打开；同时支持导入任意本地文件作为自定义模板。
- **贴合习惯的布局与命名风格**：
  - 支持在 **折叠「新建文件 ▶」二级菜单**（默认，不污染访达右键）与 **平铺一级菜单** 之间实时切换；
  - 支持 **macOS 风格**（`未命名.txt`、`未命名 2.txt`）与 **Windows 风格**（`新建文本文档.txt`、`新建文本文档 (2).txt`）自动防重名；
  - 修改配置后通过分布式通知即时热同步至访达扩展，无需重启访达。
- **智能兼容 iCloud 桌面与云盘目录（按需开启）**：本地用户默认保持 100% 零常驻、零辅助功能权限；若系统开启了 iCloud「桌面与文稿文件夹」同步（macOS 14+ 限制访达扩展常规右键），设置页会自动提示并支持一键开启「iCloud 桌面兼容模式」，按 **`⌥ Option + 右键`** 即可在桌面、文稿、iCloud 云盘或 OneDrive 原地弹出原生新建菜单。
- **内置 Ed25519 签名原生自动更新**：默认关闭自动联网检查（可在设置中按需开启每日检查），菜单栏与设置页支持手动「检查更新…」，全程校验 SHA-256 与 Ed25519 签名，支持无隔离标记原子替换升级。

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

## 安装方式（macOS 13+ / Apple Silicon）

### 方式一：Homebrew 安装（推荐，Homebrew 7+）

```bash
# 1. 添加 Tap 并按最小权限仅信任 meno
brew tap MistRipple/tap
brew trust --cask mistripple/tap/meno

# 2. 安装 Meno
brew install --cask MistRipple/tap/meno

# 3. 移除隔离标记（当前为免费本地签名，暂未接入 Apple 公证）
xattr -dr com.apple.quarantine /Applications/Meno.app && open -a Meno
```

首次安装完成后打开一次 **Meno**，点击启用访达扩展（或前往 **系统设置 → 通用 → 登录项与扩展 → 访达扩展** 勾选「Meno 新建文件」），即可在访达空白处右键使用。

**升级：**
```bash
brew update && brew upgrade --cask MistRipple/tap/meno && xattr -dr com.apple.quarantine /Applications/Meno.app && open -a Meno
```

**卸载：**
```bash
# 卸载应用
brew uninstall --cask meno

# 若需同时清除本地配置与自定义模板数据
brew uninstall --cask --zap meno
```

### 方式二：手动下载 DMG

前往 [Releases](https://github.com/MistRipple/meno-releases/releases/latest) 下载 `Meno-v*-arm64.dmg`，拖入「应用程序」后执行一次：
```bash
xattr -dr com.apple.quarantine /Applications/Meno.app
```

## 常用快捷键与交互

| 操作 | 快捷键 / 交互 |
| :--- | :--- |
| 切换「通用 / 文件类型 / 关于与更新」 | `⌘1` / `⌘2` / `⌘3` |
| 快速搜索文件类型 | `⌘F` |
| 添加自定义文件类型 / 模板 | `⌘N` |
| 重新扫描本机已安装软件 | `⌘R` |
| 访达右键新建文件 | 在桌面或任意可写文件夹空白处右键 → **新建文件** |
| 访达顶栏快捷新建 | 访达窗口顶栏右键「自定义工具栏…」，拖入 **新建文件** 按钮即可点击直达 |
| iCloud 桌面 / 云盘新建 | 在设置「通用」开启兼容模式后，按 **`⌥ Option + 右键`** 直接呼出原生新建菜单 |
| 关闭设置并释放主程序内存 | `⌘W` 或关闭窗口（访达扩展继续按需工作） |

## 常见问题

- **更新后右键菜单不见了？**
  由于 Meno 目前采用免费本地签名，通过 Homebrew 或 DMG 覆盖更新后需执行一次 `xattr -dr com.apple.quarantine /Applications/Meno.app && open -a Meno`，启动 Meno 时会自动重新注册并启用新版访达扩展（设置窗口可直接关闭）。
- **访达本地文件夹有「新建文件」，但桌面右键没有？**
  若你开启了系统 **iCloud 云盘 → 桌面与文稿文件夹** 同步，macOS 14+ 会在系统层屏蔽访达扩展在 iCloud 桌面的常规右键。请打开 Meno → **通用** 开启 **「iCloud 桌面兼容模式」** 并授予「辅助功能」权限，之后在桌面或任意云盘文件夹按 **`⌥ Option + 右键`** 即可原地新建文件。
- **启用扩展后，本地桌面右键仍未立刻出现「新建文件」？**
  macOS 访达的桌面视图有时不会立刻附着新启用的扩展：请先确认「系统设置 → 通用 → 登录项与扩展 → 访达扩展」已勾选「Meno 新建文件」，然后按住 `Option` 右键程序坞（Dock）里的「访达」图标选择 **重新开启**，桌面右键菜单会立即生效。

## 问题反馈与建议

欢迎直接在本仓库提交 [Issue](https://github.com/MistRipple/meno-releases/issues/new/choose) 反馈 Bug 或提出体验建议！
