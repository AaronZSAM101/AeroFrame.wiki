# 群晖 NAS 部署

特别提醒：群晖用户按 `amd64` / `linux/amd64` 镜像部署。Container Manager 如果出现平台或架构选项，请选 `linux/amd64`。

推荐路线：

```text
浏览器 HTTPS
  -> 群晖 DSM 反向代理 / 证书
  -> photo-viewer 容器 HTTP
  -> /photos 照片目录
```

这样 photo-viewer 不需要自己管理证书，群晖负责 HTTPS 和证书续期。

## 1. 准备照片共享文件夹

在群晖上，建议把照片放在真正的共享文件夹里，例如：

```text
/volume1/photo
/volume1/Aviation
/volume1/docker/photo-viewer/photos
```

注意：

- Container Manager 挂载的目录需要是容器能访问的共享文件夹。
- 不建议挂一个软链接目录。容器里看到软链接后，软链接指向的真实位置未必也被挂进去了，容易出现“能看到名字但打不开文件”。
- 排查真实路径时，不要只看 `ls -l` 的软链接结果；用 `mount` 看实际挂载点和共享文件夹位置更可靠。

## 2. 用 Container Manager 创建容器

在 Container Manager 里创建容器时，填这些配置。

镜像：

```text
ghcr.io/aaronzsam101/aeroframe:latest
```

端口：

```text
本地端口 3000 -> 容器端口 80
```

卷：

```text
/volume1/你的照片共享文件夹 -> /photos
```

环境变量：

```text
PHOTOS_DIR=/photos
READ_ONLY=false
```

如果只想浏览，不想在网页里出现删除、移动、重命名这些功能：

```text
READ_ONLY=true
```

## 3. 确认群晖挂载权限

这里也有两个“只读”概念：

- photo-viewer 的 `READ_ONLY` 控制网页里的增删改功能。
- 群晖 Container Manager 的卷权限控制容器是否真的能改文件。

如果群晖里把卷挂成只读，那么即使 `READ_ONLY=false`，网页上点删除、移动、重命名也会失败，因为容器没有写权限。

想允许管理照片时：

- `READ_ONLY=false`
- Container Manager 的 `/photos` 卷不要选只读
- 群晖共享文件夹权限也要允许容器运行用户读写

想只浏览时：

- `READ_ONLY=true`
- 群晖卷可以设为只读，这样更保险

## 4. 配置 HTTPS

推荐用 DSM 反向代理：

1. `控制面板 -> 安全性 -> 证书`，申请或导入证书。
2. `控制面板 -> 登录门户 -> 高级 -> 反向代理服务器`，新增规则。

来源：

```text
协议: HTTPS
主机名: photo.yourdomain.com
端口: 443
```

目标：

```text
协议: HTTP
主机名: 127.0.0.1
端口: 3000
```

然后在证书设置里，把 `photo.yourdomain.com` 绑定到对应证书。

访问：

```text
https://photo.yourdomain.com
```

## 5. 如果想让容器自己启 HTTPS

不推荐作为首选，但支持。

把证书和私钥放到群晖目录，例如：

```text
/volume1/docker/photo-viewer/certs/fullchain.pem
/volume1/docker/photo-viewer/certs/privkey.pem
```

额外挂载：

```text
/volume1/docker/photo-viewer/certs -> /certs:ro
```

环境变量：

```text
PHOTOS_DIR=/photos
HOST=0.0.0.0
PORT=3443
HTTPS_CERT_PATH=/certs/fullchain.pem
HTTPS_KEY_PATH=/certs/privkey.pem
READ_ONLY=false
```

端口：

```text
本地端口 3443 -> 容器端口 3443
```

访问：

```text
https://你的NAS地址:3443
```
