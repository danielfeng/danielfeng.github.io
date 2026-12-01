---
title: 用 Dokploy 给内网项目做 git push 即上线
date: 2026-12-01 18:00:00
tags: [Dokploy, Gitea, 本地部署]
categories: [本地部署]
description: 在已有 Caddy 统一反代的内网里，用 Dokploy 接 Gitea，让新项目 git push 后走泛域名 HTTPS 预览。
---

内网已经用 Caddy 统一了域名和 HTTPS，但每加一个项目还是要改 DNS、改 Caddy。把预览放到另一台机器上的 Dokploy 之后，`git push` 就能在 `https://<项目>.app.home.arpa` 打开，不用再动路由器和 Caddy，也不占 NAS。

## 架构

下面统一用 `*.home.arpa` 和文档示例 IP，实际换成自己的：DNS `192.0.2.1`，Gitea `192.0.2.10`，Caddy `192.0.2.20`，Dokploy `192.0.2.30`。

开发机 `git push` 到 Gitea，Webhook 触发 Dokploy。Dokploy v0.31.4 和自带的 Traefik v3.7.19 跑在另一台 Arch Linux 上，面板端口改到 3005，避开已经占用的 3000。

访问仍走原来的 Caddy：`deploy.home.arpa` 转到 `192.0.2.30:3005`，`*.app.home.arpa` 转到 `192.0.2.30:80`。要透传原始 Host，Dokploy 才能按域名把请求送到对应项目。TLS 在 Caddy 终结，Dokploy 侧关掉 HTTPS，内部走 HTTP。

![架构流程](/images/posts/dokploy-preview/架构流程.png)

Caddy 在原有 `virtualHosts` 上补两条：

```nix
virtualHosts."deploy.home.arpa".extraConfig = ''
  import home_tls
  reverse_proxy 192.0.2.30:3005
'';

virtualHosts."*.app.home.arpa".extraConfig = ''
  import home_tls
  reverse_proxy 192.0.2.30:80
'';
```

路由器 dnsmasq：

```
address=/deploy.home.arpa/192.0.2.20
address=/.app.home.arpa/192.0.2.20
```

## 几个容易踩的坑

### 安装脚本写死了 3000

官方安装脚本会检查并绑定宿主机 `3000`。先下载脚本，改端口后再装：

```bash
curl -sSL https://dokploy.com/install.sh -o install.sh
sed -i 's/port_in_use 3000/port_in_use 3005/' install.sh
sed -i 's/--publish published=3000,target=3000,mode=host/--publish published=3005,target=3000,mode=host/' install.sh
sudo ADVERTISE_ADDR=192.0.2.30 sh install.sh
```

容器内仍是 3000，只映射到宿主机 3005。原来占用 3000 的服务不用停。

### `*.home.arpa` 盖不住二级子域

通配符证书只匹配一个标签：`*.home.arpa` 能给 `gitea.home.arpa` 用，盖不住 `smoke.app.home.arpa`。重签时在 SAN 里补上 `*.app.home.arpa` 和 `app.home.arpa`，用原来的 CA 即可。已经信任这张 CA 的设备不用再装根证书。

![证书 SAN 示意](/images/posts/dokploy-preview/证书 SAN 示意.png)

### 只改 Caddy 文本时用离线重建

在 Mac 上用 deploy-rs 跨架构拉 `cache.nixos.org` 容易超时。只改 Caddy 配置、不需要新包时，把 flake rsync 到 NixOS 主机后跑：

```bash
sudo nixos-rebuild switch --offline --flake /path/to/flake#hostname
```

大约 15 秒。

### Dokploy 主机要信任自签 CA

否则访问 `https://gitea.home.arpa` 会报证书错误。Arch Linux 把 CA 放到 `/etc/ca-certificates/trust-source/anchors/`，再执行：

```bash
sudo trust extract-compat
```

### Gitea 28.x 要把内网 Webhook 写进白名单

Gitea 28.4 会拦发往内网的 Webhook，报错类似：

```
dial tcp 192.0.2.30:3005: denied by egress policy: 192.0.2.30(192.0.2.30) needs an explicit IP allow entry (non-public address)
```

从 28.x 起，`ALLOWED_HOST_LIST` 已从 `[webhook]` 挪到 `[security]`。默认 `EGRESS_MODE = lax` 仍要对私有地址显式放行。在 `$GITEA_HOME/config/app.ini` 里加上：

```ini
[security]
ALLOWED_HOST_LIST = 192.0.2.30/32:3005
```

然后 `docker restart gitea`，Webhook 就会恢复 `200 OK`。

## 怎么验收

2026-11-26 实测。域名和地址换成自己的。

```bash
dig +short deploy.home.arpa @192.0.2.1          # 192.0.2.20
dig +short smoke.app.home.arpa @192.0.2.1       # 192.0.2.20

# 在 Dokploy 主机上
curl -sfI https://gitea.home.arpa               # HTTP/2 200

curl -sI --cacert /path/to/home-ca.crt https://deploy.home.arpa
# HTTP/2 307，跳到登录或注册
```

访问 `https://smoke.app.home.arpa` 应返回 `HTTP/2 200`，响应头有 `via: 1.1 Caddy`，Host 仍是这个域名。Webhook 投递应返回 `200`，响应类似 `{"message":"Application deployed successfully"}`。现有服务（如 `gitea.home.arpa`）和原来占用 3000 端口的服务都应正常。

## 第一次接上 Gitea

1. 打开 `https://deploy.home.arpa`，创建管理员账号。
2. Dokploy 左侧 Git → Gitea → Add Gitea Provider，URL 填 `https://gitea.home.arpa`。
3. 到 Gitea 的设置 → 应用 → OAuth2 应用里新建，按提示填回 Redirect URI、Client ID、Client Secret。
4. 新建 Application，选仓库和 `main` 分支，打开 Auto Deploy。Domains 填 `<项目名>.app.home.arpa`，关掉 Dokploy 侧的 HTTPS（TLS 已由 Caddy 终结，内部走 HTTP `:80`），再点 Deploy。

参考：
- [Dokploy Installation](https://docs.dokploy.com/docs/core/installation)
- [Gitea Configuration Cheat Sheet](https://docs.gitea.com/administration/config-cheat-sheet)
- [Gitea Webhooks](https://docs.gitea.com/usage/webhooks)
- [RFC 9525 §6.3](https://www.rfc-editor.org/rfc/rfc9525.html#section-6.3)（通配符证书只匹配一个标签）
