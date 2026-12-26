# 单文件应用

在 [Releases](https://github.com/AaronZSAM101/AeroFrame/releases) 中选择对应平台的压缩包。macOS 解压后将 `AeroFrame.app` 拖入「应用程序」并双击打开；Windows 运行 `AeroFrame.exe`；Linux 运行 `AeroFrame`。macOS 和 Windows 均使用网页端的 AeroFrame 图标。

| 文件 | 平台 |
| --- | --- |
| `AeroFrame-macos-arm64.zip` | macOS 11 及以上，Apple Silicon |
| `AeroFrame-macos-x64.zip` | macOS 11 及以上，Intel |
| `AeroFrame-windows-x64.zip` | Windows 10/11，x64 |
| `AeroFrame-linux-x64.zip` | Linux x64，glibc 2.35 及以上 |
| `AeroFrame-linux-arm64.zip` | Linux ARM64，glibc 2.35 及以上 |

M 系列芯片的 Mac 请使用 `macos-arm64`，其中启动器和内置服务均为原生 ARM64，无需 Rosetta。`macos-x64` 用于 Intel Mac。打包流程检查启动器和服务的架构，防止混装。可选工具也应选择适配当前芯片的版本。[Apple 的 Rosetta 说明](https://support.apple.com/zh-cn/102527)指出，macOS 28 起仅保留针对部分旧游戏的 Rosetta 功能。

首次启动会出现系统文件夹选择器，选择照片目录后自动打开浏览器。页面中的「目录」可以重新选择文件夹，也支持手动输入路径。选择取消时会打开空图库和目录设置，方便稍后继续。Linux 的系统选择器使用桌面环境的 XDG Desktop Portal；无可用选择器时可手动输入路径。

左上角可切换“筛图模式 / 成片模式”，通过对应工作区的“目录”分别保存照片库。筛图和全尺寸 RAW 的操作见 [筛图工作流](https://github.com/AaronZSAM101/AeroFrame/wiki/Culling)。

程序内嵌完整网页资源，基础 JPG/PNG/WebP/TIFF 浏览无需安装 Node、Rust、容器或独立服务器。RAW 全尺寸解码使用内置 rawler；RAW 内嵌预览及部分镜头元数据依赖可选的 ExifTool；OCR 依赖可选的 Tesseract，写回原图 EXIF 依赖 ExifTool。相关工具应在系统 PATH 中，安装后重启应用以重新探测。

单文件应用与服务器版共用前端及 EXIF 读取逻辑。首次读取图库时先显示照片，后台提取的 EXIF 会自动更新到列表和大图信息面板。基础 EXIF 读取使用内置解析器。

本地应用仅监听 `127.0.0.1`，默认自动分配空闲端口。目录选择与写操作使用本次进程的令牌保护。macOS 通过菜单或 Dock 中的「退出 AeroFrame」关闭本地服务，日志位于 `~/Library/Logs/AeroFrame/app.log`。命令行启动时可按 Ctrl+C 退出。关闭浏览器页面会保留后台服务。

目录记录和状态缓存默认存放在：

- macOS：`~/Library/Application Support/AeroFrame/`
- Windows：`%LOCALAPPDATA%\AeroFrame\`
- Linux：`${XDG_CONFIG_HOME:-~/.config}/AeroFrame/`

`AEROFRAME_DATA_DIR` 可以指定设置目录。`PHOTOS_DIR` 可显式指定启动图库，`PORT` 可指定端口，`--no-browser` 可关闭启动时的自动选目录和打开浏览器，适合脚本验证。单文件应用在每个平台原生构建；macOS 和 Windows 的产物当前未做发布者证书签名，可能出现系统安全提示。

从源码构建当前平台版本（单文件构建使用 Rust 1.97.1，服务端容器继续使用原有工具链）。macOS 打包需要 Xcode Command Line Tools；Windows 构建需要 MSVC 和 Windows SDK 的 `rc.exe`。Linux 构建机需安装 `pkg-config` 和 `libwayland-dev`，运行机需有桌面环境的 Wayland 客户端库及目录选择器服务：

```bash
npm --prefix frontend ci
npm --prefix frontend run build
cargo build --release --locked --manifest-path backend/Cargo.toml --features standalone
```

五个平台的压缩包及 SHA-256 校验文件由 [Release 工作流](https://github.com/AaronZSAM101/AeroFrame/wiki/Development#构建与发布)统一生成。macOS 包含一个 `.app` 应用，内置启动器、服务和图标；Windows 和 Linux 各包含一个可执行文件。图标由 `ops/generate-app-icons.py` 在 macOS 上从品牌 SVG 生成。下载后可以用校验和文件核对完整性。
