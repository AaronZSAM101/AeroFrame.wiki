# 开发者附录

## 项目概览

本项目前后端分离：`backend/` 是 Rust + actix-web 服务，`frontend/` 是 TypeScript + React + antd 单页应用。构建镜像时前端会打包成静态文件并和后端一起放进一个容器，适合在本机、NAS、家庭服务器上浏览大量照片。桌面端复用同一套服务与前端，提供原生窗口和菜单栏托盘。Release 统一打包单文件应用和桌面应用，并调用 Docker 工作流构建服务器镜像。

单文件应用和桌面应用的源码构建见 [单文件应用](https://github.com/AaronZSAM101/AeroFrame/wiki/Single-File-App) 和 [桌面应用](https://github.com/AaronZSAM101/AeroFrame/wiki/Desktop-App)。

## 支持的图片格式

JPG、PNG、WebP、TIFF、RAW（CR2 / CR3 / NEF / ARW / DNG / ORF / RW2 等）。RAW 的缩略图和普通预览使用内嵌 JPEG，100% 查看优先使用合适的相机 JPEG，也可通过 rawler 解码 RAW。详见 [筛图工作流](https://github.com/AaronZSAM101/AeroFrame/wiki/Culling)。

## 工作区

`/finished/` 为成片工作区，`/culling/` 为筛图工作区。后端为每个工作区分别初始化 `AppState`，通过 Actix scope 注入独立状态；公共 API 与图片路由由同一份注册函数提供。例如 `/finished/api/photos` 和 `/culling/api/photos` 分别读取对应目录，文件操作、标签、拍摄点和各类缓存使用各自上下文。根级旧 API 和照片路由继续指向成片工作区。

前端切换模式时导航到目标工作区的 URL，各页面根据路径确定接口和图片资源前缀。浏览偏好与最近页面按工作区保存；切换前等待待保存标签完成，并取消在途 RAW 请求。`library.json`、`culling-library.json`、`workspace.json` 保存目录与默认模式，目录环境变量优先。

## API 端点

下表列出公共后缀；可加 `/finished` 或 `/culling` 前缀选择工作区。

| 路由 | 说明 |
---|---
| `GET /` | 前端页面 |
| `GET /view/:path` | 独立单张查看页，支持直接访问和刷新 |
| `GET /cull/:path` | 当前文件夹筛图页，支持直接访问和刷新 |
| `GET /api/config` | 前端配置，含 `workspace`、`photosDir`、`preferredWorkspace` |
| `POST /api/admin/workspace` | 保存启动模式：`{workspace: "finished" \| "culling"}` |
| `GET /api/photos?sort=` | 照片列表 JSON，包含 `rating`（0–5）和 `keep`；响应头 `x-scan-errors` / `x-scan-truncated` 报告部分扫描失败与截断 |
| `GET /api/scan/status` | 最近一次目录扫描的错误、截断与计数 |
| `GET /api/folders` | 照片库内的目录列表 |
| `POST /api/cache/refresh` | 清空缩略图 / 预览图内存缓存 |
| `GET /photos/:path` | 原图 |
| `GET /thumb/:path` | 缩略图 |
| `GET /preview/:path` | 最大 2400px 预览图 |
| `POST /api/raw/cancel` | 用 `{id}` 取消带同一 `request_id` 的全尺寸 RAW 请求（含排队任务） |
| `GET /full/:path` | 全尺寸 RAW 的 sRGB JPEG；校验路径和输入大小后流式返回，解码失败关闭流，客户端保留预览 |
| `POST /api/cull` | 更新星级或保留标记：`{src, rating?, keep?}`；返回 `{src, rating, keep}`；只读模式返回 403 |
| `POST /api/stage` | 暂存文件操作 |
| `GET /api/stage/list` | 待执行操作列表 |
| `POST /api/stage/remove/{id}` | 撤销一个待执行操作 |
| `POST /api/stage/clear` | 清空待执行操作 |
| `POST /api/stage/apply` | 应用暂存操作 |
| `GET /api/trash/list` | 回收站列表 |
| `GET /api/hash/:path` | 计算 SHA256 和感知哈希 |
| `GET /api/compare?a=&b=` | 对比两张照片 |
| `GET /api/similar?threshold=&limit=&max_photos=` | 扫描当前照片目录，查找相似照片 |
| `POST /api/similar/jobs?threshold=&limit=&max_photos=` | 创建后台相似照片扫描任务 |
| `GET /api/similar/jobs/:id` | 查看后台扫描进度和结果 |
| `GET /api/exif/lens/:path` | 读取照片的镜头型号 |
| `POST /api/exif/update` | 保存手动 EXIF 覆盖值 |
| `POST /api/reg/ocr` | 用机身文字识别补这张照片的机号（容器里没 tesseract 时返回 503） |
| `GET /api/spots` | 拍摄点档案：文件夹 → 坐标 |
| `POST /api/spots` | 保存一个拍摄点档案 |
| `POST /api/spots/delete` | 删除一个拍摄点档案 |
| `POST /api/spot/apply` | 把所在文件夹的档案坐标补进这张照片的 EXIF 覆盖层 |
| `GET /api/livery/feed?airport=&day=&refresh=` | 排班提醒：按机场三字码 + `YYYY-MM-DD` 取，机场和日期都先卡格式再拼 URL |
| `GET /api/livery/watch` | 关注表（本机手写的机号清单） |
| `POST /api/livery/watch` | 记一台：`{registration, name, note?, documented?}`，机号按数据源那套规则规整 |
| `POST /api/livery/watch/delete` | 删掉一台 |
| `GET /api/admin/allow_set_dir` | 是否允许运行时切换照片目录 |
| `POST /api/admin/set_photos_dir` | 运行时切换照片目录 |

`sort` 可选值：

```text
date-asc / date-desc / name-asc / name-desc / size-desc
```

图库状态写入 URL 查询参数，例如 `sort`、`view`、`scale`、`q`、`cull`、`collapse`、`open`、`closed`。页面切换使用 `pushState`，页内翻图使用 `replaceState`，前进后退通过 `popstate` 同步。筛图工作集为当前照片的直接父文件夹。

## 本地直接运行

适合已经拿到二进制文件，或者自己会 `cargo build` 的用户。

默认服务端构建从磁盘读取前端资源，需要指向已经构建好的 `frontend/dist`；`standalone` 构建将网页嵌入程序：

```bash
PHOTOS_DIR=/你的照片目录 PORT=3000 FRONTEND_DIR=./frontend/dist ./photo-viewer
```

然后打开：

```text
http://localhost:3000
```

本地运行默认是 HTTP，不需要证书。

## 本地开发

后端：

```bash
cd backend
cargo check
PHOTOS_DIR=/path/to/photos PORT=3000 FRONTEND_DIR=../frontend/dist cargo run
```

前端：

```bash
cd frontend
npm ci
npm run dev        # Vite 开发服务器，接口按 vite.config.ts 代理到后端
npm run build      # tsc -b 类型检查 + Vite 产物输出到 frontend/dist
```

前后端分离运行时需要两份进程：后端提供 `/api`、`/photos`、`/thumb`、`/preview`，前端页面从 `frontend/dist`（或 Vite dev server）加载。

构建 release：

```bash
cd frontend && npm run build
cd ../backend && cargo build --release
PHOTOS_DIR=/path/to/photos PORT=3000 FRONTEND_DIR=../frontend/dist ./target/release/photo-viewer
```

## 验证改动

后端单元测试：

```bash
cd backend && cargo test
```

前端纯函数单元测试（分组、路径、分批状态、格式化）：

```bash
cd frontend && npm test        # vitest，无浏览器依赖
```

功能与交互回归（需要 Podman，全部在容器里跑，不碰 3000 端口的生产实例）：

```bash
./verify/suite.sh localhost/aeroframe:latest
```

它会起三个临时实例（只读挂真实图库 + 可写挂临时卷 + 一份从真实库只读抽出来的 18 张样本库），跑 parity / batch4-ui / conflict-ui / mobile-ui / similar / livery 六套断言，最后打印通过或失败的套件。彩绘提醒那一套刻意不给排班数据源，只验「没配时怎么说」和本地关注表的读写闭环。细节和已知坑见 [verify/README.md](https://github.com/AaronZSAM101/AeroFrame/blob/main/verify/README.md)。

镜像装到生产之后再冒烟一次：

```bash
podman run --rm --shm-size=1g --network podman \
  -v "$PWD/verify:/work" -w /work --add-host=host.containers.internal:host-gateway \
  -e CHROME_PATH=/usr/lib/chromium/chromium -e OUT_DIR=/work/out \
  --entrypoint node docker.io/zenika/alpine-chrome:with-node prod-smoke.mjs
```

## 构建与发布

### 从网页发布

打开 [Release](https://github.com/AaronZSAM101/AeroFrame/actions/workflows/desktop.yml) → Run workflow，选择 `main`，在 `version` 输入 `v0.2.0` 或 `v0.2.0-beta.3` 等版本号。工作流自动为本次运行的提交创建标签。已有标签仅在提交一致时复用。留空版本号可在任意分支打包测试，不创建标签、发布版本或推送镜像。

### 标签与构建缓存

PR 和主分支的 CI 集中执行前端、服务端和桌面壳测试。推送版本标签（如 `v0.2.0-beta.3`）后，Release 的 `dispatch` 任务启动 `build` 任务。已进入 main 的提交共享主分支缓存，其他提交使用标签隔离的缓存。构建会校验标签对应的提交，Beta 关闭后端完整 LTO，正式版保留完整 LTO。

每次发布生成五个平台的桌面包和单文件包，并发布双架构 Docker 镜像。Linux 桌面包复用同架构 Ubuntu 22.04 单文件包中的服务端，在 Ubuntu 24.04 验证窗口和服务启动。

## 构建镜像

```bash
podman build -t aeroframe .
```

Docker 用户：

```bash
docker build -t aeroframe .
```

## Containerfile 说明

镜像是三阶段构建：

- frontend 阶段基于 `node:22-alpine`，用 `npm ci` 安装依赖并执行 `npm run build` 产出 `frontend/dist`。
- builder 阶段基于 Rust 镜像编译后端二进制。
- runtime 阶段基于 `debian:trixie-slim`，只放运行所需文件：后端二进制 + `frontend/dist`，由 `FRONTEND_DIR=/app/frontend/dist` 指向。
- 前端资源不落进二进制，运行时由 actix-web 直接从磁盘读取，并对未知路径回退到 `index.html`（SPA 路由）。

镜像默认值：

```text
PHOTOS_DIR=/photos
FRONTEND_DIR=/app/frontend/dist
PORT=80
HOST=0.0.0.0
READ_ONLY=false
```

## 项目结构

```text
photo-viewer/
├── Containerfile
├── photo-viewer-pod.yaml
├── backend/
│   ├── Cargo.toml
│   ├── Cargo.lock
│   ├── build.rs
│   └── src/
│       ├── main.rs
│       ├── lib.rs
│       ├── models.rs
│       ├── paths.rs
│       ├── handlers.rs
│       ├── file_ops.rs
│       ├── exif.rs
│       ├── exif_edit.rs
│       ├── hash.rs
│       └── utils.rs
└── frontend/
    ├── package.json
    ├── vite.config.ts
    ├── index.html
    └── src/
        ├── api/           # axios 实例与各接口封装
        ├── components/    # 头部、卡片、查看器、模态框
        ├── pages/         # GalleryPage
        ├── store/         # Redux Toolkit slice
        ├── styles/        # 主题变量与布局
        ├── types/         # 与后端 JSON 对应的类型
        ├── config/        # 前端常量
        └── utils/         # 分组、格式化、图片加载（含 *.test.ts 单元测试）
```

重构前的原生 JS 前端 `static/` 已删除，前端只保留 `frontend/`。

桌面外壳在 `desktop/`：

```text
desktop/
├── package.json
└── src-tauri/
    ├── Cargo.toml
    ├── build.rs
    ├── tauri.conf.json
    ├── Info.plist
    ├── icons/
    └── src/main.rs
```

`verify/` 是验收工具：无头浏览器跑的功能/交互/性能套件和运行脚本 `verify/suite.sh`，改代码后要重新跑，详见 [verify/README.md](https://github.com/AaronZSAM101/AeroFrame/blob/main/verify/README.md)。

## 技术栈

后端：

- Rust
- actix-web（rustls 支持 HTTPS）
- Tokio
- Rayon
- image
- kamadak-exif

前端：

- TypeScript + React
- antd 组件库
- Vite
- Redux Toolkit + react-redux
- axios
- Intersection Observer 懒加载缩略图
- 并发受限的图片加载队列

桌面外壳：

- Tauri 2
- 系统 WebView

## 性能设计

- 图片列表扫描时按 `mtime` 和 `size` 缓存 EXIF 元数据。
- 相似照片扫描会复用照片目录扫描逻辑，并把结果写入后台任务进度。
- 如设置 `PHASH_WARMUP=true`，打开照片列表后会复用同一次目录扫描结果，在后台预热相似照片所需的感知哈希缓存；默认关闭，避免普通浏览时持续读取原图。
- 运行时状态统一存放在照片根目录的 `.photo_viewer/` 下：
  - `meta.json`：照片 EXIF / 排序元数据缓存。
  - `hash_cache.json`：相似照片扫描的感知哈希缓存，按 `mtime` 和 `size` 复用。
  - `exif_overrides.json`：手动编辑的 EXIF 覆盖值；这是用户数据，不应被“刷新缓存”删除。
  - `cull_tags.json`：每张照片的星级和保留标记，属于需备份的用户数据。移动和重命名迁移标签；复制清空目标标签；删除移除标签；回收站恢复使用默认标签；EXIF 编辑保留标签。
- 首次计算感知哈希时会用有限并发加速，默认 `SIMILAR_SCAN_WORKERS=4`；如果缩略图已经在内存缓存中，会优先用缩略图计算，减少原图解码成本。
- 缩略图、预览图、单图哈希、双图比较和 OCR 共用最多 4 个并发前台图片任务，缓存命中直接返回。后台扫描也通过统一解码入口限制为最多 4 个并发解码；单张图像最多 8000 万像素、单边 20000 像素，解码器分配预算为 256 MiB。
- ExifTool / Tesseract 每次调用最多执行 25 秒，超时后终止并回收进程；输出文件受大小限制，临时文件在调用结束后删除。
- 原图下载按 64 KiB 分块传输，传输长度取自打开的文件句柄。
- 缩略图和预览图会缓存在内存中。
- 全尺寸 RAW 在可取消的子进程中串行解码；90 秒超时包含排队时间。输入上限 512 MiB、8000 万像素及单边 20000 像素，JPEG 内存缓存上限 96 MiB。缓存按完整路径、纳秒级修改时间和文件大小区分版本；刷新缓存与切库时清理。RAW 任务独立于普通预览的 256 MiB 解码预算，开发中间数据可占用更多内存。
- rawler 固定为 0.8.0（LGPL-2.1），打包附库源码、许可证及应用源码，详见源码仓库 `THIRD_PARTY_NOTICES.md`。
- 前端使用 Intersection Observer，只加载接近视口的图片。
- 图片加载队列限制并发，避免浏览器一次性加载太多图片。
- 默认服务端构建由 actix-web 从 `FRONTEND_DIR` 读取前端静态资源；`standalone` 构建通过构建脚本内嵌前端文件。
