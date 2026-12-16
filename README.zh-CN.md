# hysteria2-installer

[English](README.md) | [简体中文](README.zh-CN.md)

修订号 **2026-12-16.1**：支持自定义 **UDP** 端口，可按任意顺序与 Trojan 共存。Hysteria 代理外层是 UDP/QUIC；转发 TCP 网站流量时，外层也不会改成 TCP。普通 HTTPS 页面使用独立的 TCP 监听。

## 一键安装

将域名 A 记录指向 VM，放行 TCP 80 和 UDP 443。替换域名、邮箱及示例密码。

```bash
curl -fsSL https://raw.githubusercontent.com/sxmad/hysteria2-installer/main/install.sh | sudo bash -s -- hy2.example.com you@example.com --add-pass "001234,abc789"
```

`--add-pass` 接受一个或多个旧密码，用英文逗号分隔。新装会额外生成 16 位随机密码，省略参数则只生成随机密码。自定义端口可在末尾加 `--port 8443`，同时放行 UDP 8443。

### 追加密码和查看二维码

```bash
curl -fsSL https://raw.githubusercontent.com/sxmad/hysteria2-installer/main/install.sh | sudo bash -s -- add-password --add-pass "xyz789"
```

将 `add-password --add-pass "xyz789"` 换成 `passwords` 可刷新全部链接和二维码。每个密码都有独立的 PNG，汇总文件为 `/root/hysteria2-域名.txt`，权限 600。导入多个密码可用 `--password-file /root/旧密码文件`，每行一个，文件权限设为 600。`--add-pass` 明文参数可能出现在命令历史和进程列表中。重复执行简写命令会追加去重，省略密码时只刷新二维码。

`add-password` 自动备份、去重，服务启动失败时尝试恢复原配置。重装本安装器管理的服务时省略密码会沿用列表，显式传入会用导入的密码和新随机密码替换列表。

单密码保存在 `/etc/hysteria/config.yaml`。首次追加时会重启运行中的服务并改用[官方命令认证](https://v2.hysteria.network/docs/advanced/Full-Server-Config/#command-authentication)，客户端沿用纯密码。多密码保存在 `/etc/hysteria/passwords.txt`，每行一个，新认证立即读取。认证参数会短暂出现在本机认证进程的命令行中。

不指定端口时使用 UDP 443；域名/邮箱缺失时询问；默认随机生成 16 位密码。建议使用带 systemd 的标准 Debian/Ubuntu VM，系统软件源需提供 lego、openssl、python3、curl、iproute2、util-linux 和二维码依赖。核心及基础服务由 Hysteria 官方安装器提供。

[统一安装入口](https://github.com/sxmad/mofatizi-installer)提供 `1: all`、`2: trojan`、`3: hysteria2` 菜单，默认保留已有协议配置。

## 共存与端口

| 用途 | 端口 | 说明 |
|---|---|---|
| HY2 代理与 HTTP/3 页面 | UDP `--port`，默认 443 | 可指定 8443 等 1–65535 端口。 |
| 证书签发与续期 | TCP 80 | 与 UDP 端口无关，安装后仍需放行。 |
| 普通 HTTPS 页面 | 默认关闭 TCP 监听 | 用 `--https-port PORT` 开启；不能占用 TCP 80。 |
| 同机 Trojan | 独立的 TCP 端口 | TCP 443 与 UDP 443 可以共存。 |

新安装默认不占用 TCP 443，以下组合均可：Trojan TCP 443 + HY2 UDP 8443、Trojan TCP 8443 + HY2 UDP 443，以及两者分别使用 TCP 443/UDP 443。

脚本区分 TCP/UDP，仅在同一传输协议和端口被其他程序占用时中断；不会停止其他服务抢端口。GCP 勾选 Allow HTTPS traffic 不代表已放行 UDP 或 TCP 8443。

**旧部署：** 2026-10-18.1 及更早版本用 TCP 443 做 TLS-ALPN 验证，通常还在该端口提供 HTTPS 页面。`update` 会保留旧配置。在这种 VM 上加 Trojan，可选 TCP 8443。若必须释放旧 HY2 的 TCP 443，请显式用新版重新安装 HY2，并传入原域名、UDP 端口和密码；这会改用 HTTP-01 证书管理，HY2 可能短暂中断。脚本不会静默迁移或停止已有协议。

## 页面与参数

静态页正文为 `asdfq`，HTML 元信息为英文；默认仅通过 HY2 端口的 HTTP/3 提供。如需普通浏览器 HTTPS 页面，指定空闲 TCP 端口并放行：

```bash
sudo bash install.sh install \
  --domain hy2.example.com \
  --email you@example.com \
  --port 8443 \
  --https-port 9443
```

此时页面为 `https://hy2.example.com:9443/`；`--no-masquerade` 关闭页面，不能与 `--https-port` 同用。页面可访问不等于公网 UDP 代理已验证。

| 参数 | 行为 |
|---|---|
| `--domain` / `--email` | 必填，未提供时询问。 |
| `--port` | UDP 代理端口，默认 443。 |
| `--https-port` | 可选 TCP HTTPS 页面，默认 0（关闭）；不允许 TCP 80。 |
| `--password-stdin` | 从标准输入读取原密码；6–128 位字母、数字、点、下划线、短横线；空值会拒绝。 |
| `--version v2.x.y` | 指定 Hysteria 2 正式版。 |
| `--no-masquerade` | 不创建静态页面。 |
| `--yes` | 确认覆盖此协议已有配置。 |

换 VM 时，保留域名/SNI、UDP 端口和密码，把 A 记录改到新 VM 并申请有效证书，客户端通常无需改配置；DNS 缓存和重连仍可能导致中断。

## 证书与自动续期

新安装使用 lego HTTP-01，将证书部署到 `/etc/hysteria/cert.pem` 和 `/etc/hysteria/key.pem`；私钥仅供 root/服务组读取。账号与缓存独立保存在 `/var/lib/hysteria/lego`。

`hysteria-cert-renew.timer` 每天加随机延迟检查，到期前 30 天续期。安装和续期共用 `/run/lock/trojan-cert-renew.lock`，沿用该名字也能与旧 Trojan 的续期任务协调，避免同时抢占 TCP 80。运行期间不要删除锁文件。

部署前核对证书域名、有效期和公私钥匹配；申请失败保留已部署证书；复制失败后会重试部署已缓存的新证书。HY2 在新握手读取证书，因此续期**无需重启代理服务**。不设置周期性重启。

```bash
sudo systemctl status hysteria-cert-renew.timer --no-pager
sudo journalctl -u hysteria-cert-renew.service --since '7 days ago' --no-pager
```

HTTP-01 超时/拒绝连接时，按提示排查域名、公网 TCP 80、GCP 规则目标和主机防火墙。脚本不修改防火墙、不停止其他 Web 服务，也不跳过证书校验。

## 验证、更新与运行

安装会检查本服务 PID 的 UDP 监听、可选 TCP HTTPS 监听和启动日志；再启动临时官方客户端，经 SOCKS5 访问 Google HTTPS，取得 HTTP 204 后才生成连接链接/二维码。临时进程和文件会清理。公网 UDP、防火墙和 Shadowrocket 实际线路仍需手机验证。

客户端使用 Hysteria2、实际 UDP 端口、密码和匹配域名的 SNI/Peer。“UDP 转发”选项控制应用 UDP，不改变 HY2 外层 QUIC。

```bash
sudo systemctl status hysteria-server.service --no-pager
sudo journalctl -b -u hysteria-server.service --since '10 minutes ago' --no-pager
sudo ss -H -lunp 'sport = :8443'
sudo bash install.sh update
```

下载新脚本再执行 `update`，会保留配置、密码、证书模式、自定义端口和服务原有运行/停止状态。它更新核心及恢复策略，不把旧 TLS-ALPN 配置自动迁移成 HTTP-01。仓库更新不会自动改变 VM。还支持 `start`、`stop`、`restart`、`status`。

恢复策略保存在 `/etc/systemd/system/hysteria-server.service.d/20-hysteria2-installer.conf`：异常退出 5 秒后重试，300 秒内最多启动 5 次，并开启内存记账；主动停止不会被拉起。达到限制后先修复原因，再执行 `systemctl reset-failed hysteria-server.service` 和 `systemctl start hysteria-server.service`。保留管理员自己的 drop-in。

## 长期内存与卸载

安装脚本执行完即退出，长期内存属于核心进程。默认不设置定时重启、固定内存上限、内核 TCP BBR、Nginx、Docker 或外部回落代理；配置 HY2 自身 QUIC BBR。功能测试不能证明连续多天无泄漏。

建议在相似负载/空闲条件下观察 24–72 小时：

```bash
sudo systemctl show hysteria-server.service \
  -p MainPID -p MemoryCurrent -p MemoryPeak -p NRestarts -p Result
proxy_pid=$(systemctl show hysteria-server.service -p MainPID --value)
ps -p "$proxy_pid" -o pid,etimes,rss,%mem,cmd
free -h
sudo journalctl -k --since '24 hours ago' | grep -Ei 'oom|out of memory|killed process'
df -h / /var/log
```

RSS 单位 KiB，cgroup 内存单位字节；日志/磁盘增长与堆内存泄漏不同。保留版本、负载、运行时间、采样及脱敏日志。存在上游修复时优先更新核心；任意设置重启周期或低内存上限不能修复泄漏，可能造成断线。

`sudo bash install.sh uninstall` 删除 HY2 及自己的续期任务，保留配置备份和归属未知的文件/目录，不删除 Trojan 或共享锁；不需要重启 VM。

## 测试

```bash
bash test_startup.sh
python3 test_service_policy.py
python3 test_coexist.py
HYSTERIA_TEST_BINARY=/path/to/hysteria bash test_proxy.sh
# 仅在一次性测试用 systemd 环境执行：
sudo env HYSTERIA_TEST_SYSTEMD=1 bash test_service_systemd.sh
```

覆盖启动、TCP/UDP 分离、自定义配置与更新、HTTP-01 锁、真实证书下续期和失败恢复、TLS/认证/转发及 systemd 恢复。统一仓库另有真实 Trojan/HY2 两种启动顺序共存测试。这些不能替代公网 ACME/GCP/Shadowrocket 验证或多天运行观察。

## TCP 80 已有网站时

旧 Trojan 部署可能带有 Nginx/Apache，长期占用 TCP 80。修改代理的 TCP/UDP 端口不能解决这个证书冲突。先运行 `sudo ss -ltnp 'sport = :80'` 确认进程。

配置现有网站，让 `http://你的域名/.well-known/acme-challenge/TOKEN` 对应 `/实际网站目录/.well-known/acme-challenge/TOKEN`，然后在安装命令中增加 `--acme-webroot /实际网站目录`。目录必须存在且为绝对路径；脚本不会猜测 `/var/www/html`、修改网站配置或停止网站。公网 TCP 80 仍须放行。已有站点可能重定向或拒绝新域名，不能仅凭目录存在就认定可用。

签发和以后自动续期都会使用此目录，不能安装后删除验证路径。仅新建的公开验证文件使用可读权限，不修改已有网站目录权限；ACME 账号和私钥仍保存在私有目录。`update` 不会改证书模式；更改模式需重新安装。已有本安装器的状态文件时，省略密码即可沿用原列表。

参考[已有网站与失败重试说明](https://github.com/sxmad/mofatizi-installer/blob/main/README.zh-CN.md#tcp-80-已有网站时)。不要只临时停止 Web 服务完成安装，否则以后自动续期仍会遇到端口冲突。
