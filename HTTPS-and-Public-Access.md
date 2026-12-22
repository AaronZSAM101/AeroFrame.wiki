# HTTPS 和公网访问

本地使用不需要 HTTPS：

```text
http://localhost:3000
```

NAS 或公网建议使用 HTTPS。推荐优先级：

1. 群晖 DSM 反向代理管理 HTTPS 证书。
2. Caddy / Nginx / oauth2-proxy 管理 HTTPS 和认证。
3. photo-viewer 自己读取证书启 HTTPS。

本项目目前没有内置登录系统，因此，只要能访问网页的人，就能浏览照片；如果 `READ_ONLY=false` 且文件挂载可写，还能管理照片。所以公网使用时请务必加认证。

## 只是自己看，最省事的一档

不用另起 oauth2-proxy / Authentik 这类服务：DSM「登录门户 → 反向代理规则」里给这条规则勾上验证方式 Basic，浏览器就会自己弹账号密码框，photo-viewer 一行代码都不用改；Caddy 的等价写法是一行 `basic_auth`。

想确认它没漏到公网，只看两件事：路由器和 DSM 上没有把 3000 转出去的端口映射、也没有指向这台机器的 DDNS 记录。手机在外网想看，用 Tailscale / WireGuard 进内网，比给它配一套账号系统便宜得多。

本地自签名证书示例：

```bash
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout localhost-key.pem \
  -out localhost-cert.pem \
  -days 365 \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"

HTTPS_CERT_PATH=./localhost-cert.pem \
HTTPS_KEY_PATH=./localhost-key.pem \
PHOTOS_DIR=/path/to/photos \
PORT=3443 \
cargo run --release --manifest-path backend/Cargo.toml
```

打开：

```text
https://localhost:3443
```

自签名证书会触发浏览器安全提示。NAS 上建议使用可信 CA 签发的证书，或者让 DSM 反向代理处理证书。
