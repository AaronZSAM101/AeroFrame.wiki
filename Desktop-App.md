# 桌面应用

从 [Releases](https://github.com/AaronZSAM101/AeroFrame/releases) 下载以 `AeroFrame-Desktop-` 开头的安装包。首次启动时选择照片目录。左上角可切换筛图模式和成片模式，两个模式可分别设置目录。详见[筛图工作流](https://github.com/AaronZSAM101/AeroFrame/wiki/Culling)。

## macOS

| 文件 | 平台 |
| --- | --- |
| `AeroFrame-Desktop-macos-arm64.dmg` | macOS 11 及以上，Apple Silicon |
| `AeroFrame-Desktop-macos-arm64.zip` | macOS 11 及以上，Apple Silicon |
| `AeroFrame-Desktop-macos-x64.dmg` | macOS 11 及以上，Intel |
| `AeroFrame-Desktop-macos-x64.zip` | macOS 11 及以上，Intel |

打开 DMG 后将 `AeroFrame Desktop.app` 拖入「应用程序」；使用 zip 时先解压，再做同样的拖入操作。首次启动如果没有保存过照片目录，会打开空图库和目录设置，可点「浏览文件夹…」或手动输入路径。关闭窗口后应用留在菜单栏；点击菜单栏图标选择「显示主窗口」「检查更新」或「退出 AeroFrame」，也可以按 Cmd+Q 退出。关闭窗口不会停止本地服务。

桌面版优先监听 `127.0.0.1:47821` 到 `47840` 之间的空闲端口，使主题、GPS 图源、浏览偏好等 `localStorage` 数据在多次启动之间保留；这些偏好与浏览器打开单文件版时按端口分开存放。照片目录、EXIF 缓存、ExifTool / Tesseract 的用法和数据目录与单文件版相同；日志位于 `~/Library/Logs/AeroFrame/app.log`。桌面应用使用 ad-hoc 签名，不依赖 Apple Developer 账号或公证。

## Windows 和 Linux

从 [Release 工作流](https://github.com/AaronZSAM101/AeroFrame/actions/workflows/desktop.yml) 下载手动构建或版本标签对应的桌面测试包。完整解压后保留同目录的 `aeroframe-server` 和 `Sources`。

- Windows x64 使用 `AeroFrame-Desktop-windows-x64.zip`，运行 `aeroframe-desktop.exe`，需要 WebView2 Runtime。
- Linux x64 / ARM64 使用 `AeroFrame-Desktop-linux-x64.tar.gz` 或 `AeroFrame-Desktop-linux-arm64.tar.gz`，运行 `./aeroframe-desktop`。构建基于 Ubuntu 24.04，需要 WebKitGTK 4.1、GTK 3 和 Ayatana AppIndicator。

这两个平台关闭主窗口即退出。

## 自动更新

带版本号的桌面应用在启动后检查 GitHub 稳定版，也可从托盘选择「检查更新」。发现适用于本机的新版本时，可以「本次跳过」或「立即更新」。确认后，窗口标题显示下载进度，应用校验大小和 SHA-256，退出并替换后重启。Apple 芯片上的 Intel 版优先获取 arm64 更新。开发构建 `0.0.0` 仅手动检查。

更新需要安装目录可写和 curl。Windows 和 Linux 便携版还需要系统 tar，Windows 使用 PowerShell。请为便携包保留独立目录，更新会替换主程序、内置服务和随包的 Sources。网络不可用时可以继续浏览本地照片。

macOS 首次安装可选 DMG，自动更新使用 ZIP。单文件应用和服务器请按各自的部署方式升级。

## 在 macOS 上从源码构建

从源码构建（Apple Silicon；Intel 将 `aarch64-apple-darwin` / `macos-arm64` 换成 `x86_64-apple-darwin` / `macos-x64`）：

```bash
npm --prefix frontend ci
python3 ops/prepare-desktop-sidecar.py --target aarch64-apple-darwin
npm --prefix desktop ci
MACOSX_DEPLOYMENT_TARGET=11.0 npm --prefix desktop run build -- --target aarch64-apple-darwin
python3 ops/package-desktop.py --target aarch64-apple-darwin --label macos-arm64
```

`prepare-desktop-sidecar.py` 会先构建前端，再构建带 `standalone` 特性的本地服务并放到 Tauri 期望的位置；前端已经构建过时可以加 `--skip-frontend`。构建需要 Node 22、Rust 1.97.1 与 Xcode Command Line Tools。产物位于 `desktop/src-tauri/target/<target>/release/bundle/macos/AeroFrame Desktop.app`，`package-desktop.py` 会生成带 SHA256 校验和的 `dist/AeroFrame-Desktop-<label>.zip` 和 `.dmg`。`.github/workflows/desktop.yml` 在 macOS 的两种架构上执行这套构建和 `verify/desktop-smoke.py`；打 `v*` 标签时把安装包附到 GitHub Release。

## 打包与分发

macOS 应用包使用 `codesign --force --deep --sign -` 做 ad-hoc 签名，校验通过后生成 zip 和包含 Applications 快捷方式的 DMG，不依赖 Apple Developer 账号、证书或公证。首次从网络下载后打开时，macOS 可能要求在「系统设置 → 隐私与安全性」中放行。

版本号、测试包和发布步骤见[构建与发布](https://github.com/AaronZSAM101/AeroFrame/wiki/Development#构建与发布)。
