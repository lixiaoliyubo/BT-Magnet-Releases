# BT磁力下载

一款基于 **Rust + Slint** 的跨平台桌面资源搜索与磁力下载工具：同一套原生界面运行在 Windows、Linux 与 macOS（不依赖 WebView2 或任何浏览器内核）。输入关键词即可爬取资源列表，打开详情解析真实磁力链接、资源信息与文件列表，一键复制磁力链接或调用迅雷下载，并支持自动检查更新与强制升级。

> 仅聚合第三方公开索引页面上已展示的信息，本应用不存储、不制作、不分发任何文件。请遵守所在地法律法规，勿用于商业传播或侵权用途。

![首页](screenshots/hero.png)

## 下载

当前版本：**v1.5.5**，下载见 [Releases](https://github.com/lixiaoliyubo/BT-Magnet-Releases/releases) 页面（仅保留最新版本）。

| 平台 | 安装包（推荐） | 裸可执行文件 |
|---|---|---|
| Windows | [`BT-Magnet-Setup-1.5.5.exe`](https://github.com/lixiaoliyubo/BT-Magnet-Releases/releases/download/v1.5.5/BT-Magnet-Setup-1.5.5.exe)（Inno Setup 安装器） | [`bt-magnet-windows-x64.exe`](https://github.com/lixiaoliyubo/BT-Magnet-Releases/releases/download/v1.5.5/bt-magnet-windows-x64.exe) |
| Linux（Debian / Ubuntu） | [`bt-magnet_1.5.5_amd64.deb`](https://github.com/lixiaoliyubo/BT-Magnet-Releases/releases/download/v1.5.5/bt-magnet_1.5.5_amd64.deb) | [`bt-magnet-linux-x64`](https://github.com/lixiaoliyubo/BT-Magnet-Releases/releases/download/v1.5.5/bt-magnet-linux-x64) |
| macOS | [`BT-Magnet-1.5.5.dmg`](https://github.com/lixiaoliyubo/BT-Magnet-Releases/releases/download/v1.5.5/BT-Magnet-1.5.5.dmg)（内含 `BT磁力下载.app` 与「应用程序」快捷方式） | [`bt-magnet-macos`](https://github.com/lixiaoliyubo/BT-Magnet-Releases/releases/download/v1.5.5/bt-magnet-macos) |

## 功能特性

- **关键词搜索与分页**：自动完成跳转与访问验证，爬取结果列表（标题、分类、大小、收录/下载时间、哈希），支持页码跳转与本地搜索历史；加载期间显示「正在爬取资源列表…」。
- **详情解析**：爬取详情中的真实磁力链接（BTIH）、资源信息（大小、下载次数、收录时间等）与文件列表；加载期间显示「正在爬取资源详情…」。
- **不展示原网站信息**：界面不显示来源站点名称、网址或跳转入口，所有内容在应用内呈现，详情底部仅保留抓取与免责声明。
- **一键操作**：详情页提供「复制磁力链接」「迅雷下载」；Windows 上检测到迅雷时自动转换为 `thunder://` 链接唤起，未检测到则回退系统默认磁力处理器；Linux / macOS 直接交给系统注册的 magnet 处理程序。
- **原生跨平台界面**：Rust + Slint 声明式 UI（femtovg OpenGL 渲染 + 软件渲染后端），暖色纸张编辑风 + 深色侧栏，支持骨架屏加载、空状态与错误重试、Toast 提示、快捷键 `Ctrl+K` / `/` 聚焦搜索、`Esc` 关闭抽屉与弹窗；Windows 可执行文件内嵌应用图标与版本信息资源。
- **注册码激活**：首次打开需输入有效注册码，验证通过后进入主界面；激活结果保存在本机，之后启动自动校验直接进入。
- **强制自动更新**：启动时自动检查新版本；发现新版本后自动弹出更新窗口并下载安装包，实时显示进度/速度/剩余时间，完成后校验 **SHA-256** 并自动安装重启，更新过程不可关闭或取消；界面不提供更新源设置，开箱即用。

![搜索结果](screenshots/results.png)

![资源详情](screenshots/detail.png)

## 安装说明

- **Windows 安装器**：运行 `BT-Magnet-Setup-1.5.5.exe`，默认按当前用户安装到 `%LOCALAPPDATA%\Programs\BTMagnet`，创建开始菜单项与可选桌面快捷方式，无需管理员权限；支持静默安装参数 `/SILENT /NORESTART /SUPPRESSMSGBOXES /RELAUNCH=1`（自动更新即用此参数）。
- **Linux `.deb`**：执行 `sudo apt install ./bt-magnet_1.5.5_amd64.deb`，安装 `/usr/bin/bt-magnet`、桌面菜单项与图标；依赖 `libc6 (>= 2.35)`、`libxkbcommon0`、`libxkbcommon-x11-0`、`libfontconfig1`、`libx11-6`、`libxcursor1`、`libxrandr2`、`libxi6`、`libgl1`、`libegl1`。裸二进制 `bt-magnet-linux-x64` 同样只依赖上述系统库。
- **macOS `.dmg`**：打开后把 `BT磁力下载.app` 拖入「应用程序」即可；应用未做 Apple 公证（notarization），首次打开需右键选择「打开」或在「系统设置 → 隐私与安全性」中允许。
- 裸可执行文件单文件即可运行，无需安装运行库或 WebView2。
- 本地数据目录：

| 平台 | 数据目录 |
|---|---|
| Windows | `%LOCALAPPDATA%\BTMagnet` |
| macOS | `~/Library/Application Support/BTMagnet` |
| Linux | `$XDG_DATA_HOME/BTMagnet`（默认 `~/.local/share/BTMagnet`） |

目录内保存搜索历史 `history.json`、注册码 `license.dat` 与更新下载缓存 `updates/`。

## 自动更新

![软件更新](screenshots/update.png)

- 应用启动时自动检查新版本，无需任何配置；在侧栏或顶栏点击「检查更新」可手动立即检查。
- 发现新版本后进入强制更新：自动弹出更新窗口并立即下载安装包，实时显示进度、速度与剩余时间；下载完成后校验 **SHA-256**，随后自动启动安装程序并重启为新版本。
- 更新窗口不可关闭、下载不可取消、无法跳过；下载或安装失败时会提示原因并提供重试入口，重试成功后继续自动安装。
- Windows 以 `/SILENT /NORESTART /SUPPRESSMSGBOXES /RELAUNCH=1` 静默安装新版本；Linux / macOS 调用系统默认程序打开下载的安装包（`.deb` / `.dmg`）。

## 常见问题

- **打开应用提示「请输入注册码」**：首次使用需粘贴有效注册码后点击「激活并进入」；激活成功会自动记住，之后启动直接进入主界面。更换设备或删除数据目录后需要重新输入。
- **搜索提示「请求过于频繁（HTTP 503）」**：抓取频率受限，稍等片刻点击「重试」即可；应用已自动完成访问验证，无需手动操作。
- **点击「迅雷下载」没有唤起迅雷**：Windows 会回退使用系统默认磁力下载工具；Linux / macOS 直接交给系统注册的 magnet 处理程序；两者都不可用时请先复制磁力链接再手动添加。
- **检查更新提示服务鉴权失败**：内置更新凭据可能已失效，前往本仓库 Releases 下载最新版本覆盖安装即可。
- **Linux 下启动失败或窗口空白**：确认已安装上述运行时库，并检查显卡驱动 / Mesa 是否提供可用的 OpenGL 或 EGL。
- **macOS 提示无法验证开发者**：应用未做 Apple 公证，右键选择「打开」或在「系统设置 → 隐私与安全性」中允许即可。

## 免责声明

本应用仅聚合第三方公开索引页面上已展示的信息，不存储、不制作、不分发任何文件，不对第三方内容的合法性、准确性或可用性负责。请遵守所在地法律法规，勿用于商业传播或侵权用途。
