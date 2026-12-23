# 环境变量说明

| 变量 | 默认值 | 说明 |
---|---|---
| `PHOTOS_DIR` | 已保存的成片目录，服务端未配置时为 `/photos` | 成片工作区目录；显式设置时优先于已保存目录 |
| `CULLING_PHOTOS_DIR` | 已保存的筛图目录，首次使用为空图库 | 筛图工作区目录，与成片目录分别配置 |
| `AEROFRAME_DATA_DIR` | 各系统的 AeroFrame 设置目录 | 保存两个工作区的目录和启动模式；容器中需持久化挂载此目录才能跨重建保留页面设置 |
| `FRONTEND_DIR` | 未设置时依次探测 `frontend/dist`、`../frontend/dist`、`/app/frontend/dist` | 前端构建产物目录，后端从这里读取 `index.html` 和 `/assets/*` |
| `PORT` | 本地程序默认 `3000`，镜像默认 `80` | 服务监听端口 |
| `HOST` | 本地程序默认 `127.0.0.1`，镜像默认 `0.0.0.0` | 服务监听地址 |
| `READ_ONLY` | `false` | photo-viewer 只读模式，设为 `true` 后禁用写操作 |
| `PHASH_WARMUP` | `false` | 打开照片列表后是否自动后台预热相似照片缓存；默认关闭，避免只是浏览时持续扫原图 |
| `SIMILAR_SCAN_WORKERS` | `4` | 相似照片扫描的后端并发数；NAS 上可调成 `2`，本地机器可用默认值 |
| `ALLOW_RUNTIME_DIR_CHANGE` | `false` | 是否允许通过管理接口在运行时切换照片目录 |
| `PHOTO_VIEWER_CACHE_DIR` | 未设置 | 把元数据缓存、pHash 缓存、EXIF 覆盖值、筛图标签和缩略图从这个目录下的子目录里读写，而不是写在照片库里的 `.photo_viewer`。照片目录挂在云盘 / FUSE 上时用 |
| `HTTPS_CERT_PATH` | 未设置 | HTTPS 证书 PEM 路径 |
| `HTTPS_KEY_PATH` | 未设置 | HTTPS 私钥 PEM 路径 |
| `AIRFRAME_URL` | 未设置 | 彩绘提醒的排班数据源根地址（它家的机场计划服务）。不设就不 externally 请求，提醒只剩本地关注表 |
| `AIRFRAME_PASSWORD` | 未设置 | 上面那台的整站密码，走 `POST /access/login` 换 cookie。只从环境变量读，密码不落进照片库目录 |
| `LIVERY_FEED_URL` | 未设置 | `AIRFRAME_URL` 的别名，两者都设时以 `AIRFRAME_URL` 为准 |
| `LIVERY_FEED_TOKEN` | 未设置 | 数据源换成 Bearer 鉴权时用，跟密码二选一 |
| `LIVERY_DEFAULT_AIRPORT` | `SHA` | 彩绘提醒默认看哪座城市的排班，`/api/config` 的 `defaultAirport` 就是它。用户在本机自己选过一次之后就一直跟着用户，这个值只兜底；不是三位字母时退回 `SHA` |

`HTTPS_CERT_PATH` 和 `HTTPS_KEY_PATH` 必须同时设置。只设置其中一个时，程序会拒绝启动，避免你误以为已经启用 HTTPS。

## 把缓存挪出照片库

默认所有状态都写在 `<照片库>/.photo_viewer/`：`meta.json`（EXIF 缓存）、`hash_cache.json`（相似照片的 pHash）、`exif_overrides.json`（手动补的拍摄时间等覆盖值）、`cull_tags.json`（星级和保留标记）和 `thumbs/`（缩略图）。2939 张照片的库大概是 3.6 MB 的 JSON 加 93 MB 缩略图。

照片目录挂在云盘 / FUSE 上时，写这些文件既慢，又会被同步客户端抢着传。设一个外部目录：

```yaml
- name: PHOTO_VIEWER_CACHE_DIR
  value: /fast-cache
```

实际落盘的位置是 `/fast-cache/<照片库路径转义>-<哈希>/`：每个照片库一份，运行时切库也不会两个库的缓存互相盖。启动横幅里的 `State/缓存 → ...` 就是它，目录建不出来会直接 warn。

搬家和备份用 `ops/backup-state.sh`（它拿容器里的后端算目标路径，不在脚本里复刻命名规则）：

```bash
ops/backup-state.sh migrate /fast-cache   # 先搬，默认不带 93MB 缩略图
ops/backup-state.sh backup                # 定期备份到 ~/photo-viewer-backups，保留最近 10 份
```

`migrate` 传的那个目录会同时当成宿主路径和容器内路径 —— Podman 虚拟机看不见 macOS 的任意路径，所以要么挑一条两边写法完全一致的路径（`photo-viewer-pod.yaml` 里 `cache-volume` 那段注释就是这个写法），要么就别搬。不加 `--with-thumbs` 的话，93 MB 缩略图由新位置自己重建，第一次浏览会边看边生成。

这一步是可选项：缓存留在库里只是脏一点、跟着云盘多同步 96 MB，功能上没有任何问题。

`exif_overrides.json`（手动 EXIF 覆盖值）和 `cull_tags.json`（星级和保留标记）是不可再生的用户数据，务必定期备份。回收站 `.trash` 属于照片库本身，不在缓存里，也别跟着删。
