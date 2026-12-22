# Podman / Docker 运行

下面命令里的 `podman` 可以换成 `docker`。

## 方式一：直接用镜像运行

项目已经在 GitHub Packages 中生成容器镜像：

```text
ghcr.io/aaronzsam101/aeroframe:latest
```

镜像页面：[AaronZSAM101/AeroFrame](https://github.com/AaronZSAM101/AeroFrame/pkgs/container/aeroframe)

镜像里默认监听容器内 `80` 端口，所以最简单的端口映射是 `3000:80`。

只浏览，不允许改照片：

```bash
podman run -d \
  --name photo-viewer \
  --restart unless-stopped \
  -p 3000:80 \
  -v /你的照片目录:/photos:ro \
  -e PHOTOS_DIR=/photos \
  -e READ_ONLY=true \
  ghcr.io/aaronzsam101/aeroframe:latest
```

允许在网页里删除、移动、复制、重命名：

```bash
podman run -d \
  --name photo-viewer \
  --restart unless-stopped \
  -p 3000:80 \
  -v /你的照片目录:/photos \
  -e PHOTOS_DIR=/photos \
  -e READ_ONLY=false \
  ghcr.io/aaronzsam101/aeroframe:latest
```

打开：

```text
http://localhost:3000
```

这里有两个“只读”概念，容易混：

- `READ_ONLY=true`：photo-viewer 自己的只读模式。前端会隐藏管理按钮，后端也会拒绝写操作。
- 挂载里的 `:ro`：容器层面的文件只读。即使 `READ_ONLY=false`，只要挂载是 `:ro`，容器也改不了照片。

想管理照片时，两边都要允许：

- `READ_ONLY=false`
- 挂载不要加 `:ro`

## 方式二：用 Pod / Kubernetes YAML

仓库里有一个示例文件：`photo-viewer-pod.yaml`。

使用前先改两处：

- `hostPath.path`：改成你的照片目录。
- `READ_ONLY`：只浏览用 `"true"`，需要管理照片用 `"false"`。

示例 YAML 默认使用 GitHub Packages 镜像：

```text
ghcr.io/aaronzsam101/aeroframe:latest
```

如果你 clone 代码后自己修改并重新构建镜像，需要把 `photo-viewer-pod.yaml` 里的 `image` 改成你自己构建出来的镜像名。例如：

```yaml
image: localhost/aeroframe:latest
```

或者：

```yaml
image: aeroframe:latest
```

启动：

```bash
podman play kube photo-viewer-pod.yaml
```

查看状态：

```bash
podman pod ps
podman ps --pod
```

看日志：

```bash
podman logs photo-viewer-pod-photo-viewer
```

停止并移除：

```bash
podman play kube --down photo-viewer-pod.yaml
```

Podman Desktop 也可以通过图形界面导入或创建 Pod。

## 让服务自己活过来

`photo-viewer-pod.yaml` 里已经写好了三层自愈，改动代码或换机器时不用重新理解一遍：

1. `restartPolicy: Always`：容器进程退出后由 Podman 重启（`podman play kube` 不给这个字段时默认也是 Always，写出来是为了显式）。
2. `livenessProbe`：Podman 会把它翻译成容器健康检查 —— `curl -f http://localhost:80/api/config`，连续失败 3 次就重启容器。所以运行镜像里必须有 `curl`，`Containerfile` 已经装了。用 `podman ps` 能看到 `(healthy)`。`readinessProbe` Podman 不实现，留着是给真正的 Kubernetes 用的。
3. VM 里的 `podman-restart.service`：**这个开关出厂是 disabled**。不打开它，机器重启、`podman machine` 重新起来之后，`restart: always` 不会帮你把容器拉回来。

macOS 上前两条不够用，因为 `podman machine` 本身不会随登录启动。仓库提供了 `ops/macos/`：

```bash
bash ops/macos/boot.sh          # 先手动跑一次，确认能起来
```

脚本是幂等的：machine 没跑就启动、顺手打开 `podman-restart.service`、等 Synology Drive 把图库挂上、已经有健康服务就什么都不做。

**当前部署选择不注册开机任务**：相册不需要 24 小时在线，机器重启后手动跑一次上面那条 `bash ops/macos/boot.sh` 就够了 —— 它把 `podman machine start`、VM 里的重启开关、等图库挂载、`play kube` 四步合成一步，不用记顺序。要真的开机自启，再往下注册 LaunchAgent：

```bash
sed -e "s|__REPO__|$(pwd)|g" -e "s|__HOME__|$HOME|g" \
  ops/macos/com.aaron.photo-viewer.launchagent.plist \
  > "$HOME/Library/LaunchAgents/com.aaron.photo-viewer.plist"
launchctl bootstrap "gui/$(id -u)" "$HOME/Library/LaunchAgents/com.aaron.photo-viewer.plist"
```

之后每次登录跑一次，另外每 15 分钟当一次看门狗；日志在 `~/Library/Logs/photo-viewer-boot.log`。不想要了就：

```bash
launchctl bootout "gui/$(id -u)/com.aaron.photo-viewer"
rm "$HOME/Library/LaunchAgents/com.aaron.photo-viewer.plist"
```

注意看门狗会把手动 `podman stop` 掉的服务在 15 分钟内拉回来，要长期停用就先 `bootout`。

群晖 Container Manager 用同样的 YAML 时，在容器常规设置里勾“自动重启”即可，DSM 会自己处理开机拉起。

## 方式三：用图形界面创建容器

在 Podman Desktop、Docker Desktop 或群晖 Container Manager 中，核心配置都一样：

镜像：

```text
ghcr.io/aaronzsam101/aeroframe:latest
```

如果界面让你选择平台或架构，群晖用户请选择：

```text
linux/amd64
```

端口：

```text
宿主机 3000 -> 容器 80
```

卷挂载：

```text
/你的照片目录 -> /photos
```

环境变量：

```text
PHOTOS_DIR=/photos
READ_ONLY=true 或 false
```

如果图形界面要求填写容器端口，请填 `80`，除非你额外设置了 `PORT=3000`。
