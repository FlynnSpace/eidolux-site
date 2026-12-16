# 自托管 Memos：VPS 原生二进制 + Caddy 非 443 端口 HTTPS

个人随手记服务采用开源 [Memos](https://github.com/usememos/memos)（部署版本 `26.11.3`），通过 NameSilo 添加子域名 A 记录 `memos.eidolux.party` 指向自有 Debian 12 VPS，最终访问入口为 `https://memos.eidolux.party:8443`（访问 `http://memos.eidolux.party` 自动 301 跳转）。主站 `eidolux.party` 仍走 GitHub Pages，互不影响。

**部署架构**：

- **运行时**：官方预编译 Linux `amd64` 二进制（`/usr/local/bin/memos`），由专用系统用户 `memos` 通过 `systemd`（`memos.service`）托管，仅监听 `127.0.0.1:5230`，数据库采用默认 SQLite，所有持久化数据位于 `/var/lib/memos`，环境配置位于 `/etc/memos/memos.env`。
- **反向代理与证书**：Caddy（`/etc/caddy/Caddyfile`）监听 `80` 与 `8443` 端口，禁用 `tls-alpn-01` 并通过 `80` 端口的 `http-01` 自动签发与续期 Let's Encrypt 证书，将 `https://memos.eidolux.party:8443` 反向代理至 `127.0.0.1:5230`。
- **防火墙**：`ufw` 放行 `80/tcp` 与 `8443/tcp`，不对外暴露 `5230`。

**Considered Options**:

- **Docker Compose 部署**：官方最常见方案，便于容器化迁移。放弃原因：目标 VPS 为 1GB 小内存机型，引入 Docker daemon 会带来额外常驻内存与磁盘开销；Memos 本身是单文件 Go 二进制，配合 `systemd` 实测仅占 ~23MB 内存。
- **直接占用标准 443 端口**：VPS 443 端口已由其他常驻服务占用，避免端口冲突与改造现有服务的风险，改用 `8443` 承载 HTTPS 并保留 `80` 端口做自动证书续期与跳转。
- **Cloudflare Tunnel（标准 443，无需开放端口）**：需将域名 NS 迁入 Cloudflare，结合 ADR-0005 已放弃 Cloudflare 生态，暂不引入额外 DNS 托管层。

**Consequences**:

- **备份**：只需定期备份 `/var/lib/memos`（含 SQLite 数据库与附件）。
- **升级**：从 GitHub Releases 下载新版 `memos_*_linux_amd64.tar.gz`，校验 `checksums.txt` 后替换 `/usr/local/bin/memos` 并执行 `systemctl restart memos`。
- **安全边界**：本仓库为 public，此 ADR 刻意不记录 VPS 公网 IP、SSH 密钥路径及 443 端口宿主服务细节；敏感运维信息另存于私有笔记库。
