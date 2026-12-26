# 先选一种部署方式

如果你只是自己电脑上用：

- macOS 推荐桌面版：原生窗口，关闭窗口后留在菜单栏，不需要浏览器。
- Windows 和 Linux 可下载[桌面应用](https://github.com/AaronZSAM101/AeroFrame/wiki/Desktop-App)，解压后运行。
- 希望在浏览器中使用可选[单文件应用](https://github.com/AaronZSAM101/AeroFrame/wiki/Single-File-App)。

如果你在群晖 NAS 上用：

- 推荐：Container Manager 创建容器，DSM 反向代理负责 HTTPS 证书。
- 可以直接使用 GitHub Packages 中已经构建好的镜像，不需要在 NAS 上自己编译。
- photo-viewer 容器内部继续跑 HTTP，这样证书续期最省心。
- 群晖用户请选择 `amd64` / `linux/amd64` 镜像。

如果你熟悉 YAML：

- Podman 可以用 `photo-viewer-pod.yaml` 创建 Pod。
- 也可以直接用镜像创建容器并挂载照片目录。
- Podman Desktop、Docker Desktop、群晖 Container Manager 都有图形界面，可以不用手敲完整命令。

具体步骤见 [桌面应用](https://github.com/AaronZSAM101/AeroFrame/wiki/Desktop-App)、[单文件应用](https://github.com/AaronZSAM101/AeroFrame/wiki/Single-File-App)、[Podman / Docker 运行](https://github.com/AaronZSAM101/AeroFrame/wiki/Podman-and-Docker)、[群晖 NAS 部署](https://github.com/AaronZSAM101/AeroFrame/wiki/Synology-NAS) 和 [HTTPS 和公网访问](https://github.com/AaronZSAM101/AeroFrame/wiki/HTTPS-and-Public-Access)。
