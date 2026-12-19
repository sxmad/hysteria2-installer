# hysteria2-installer

[简体中文](README.zh-CN.md) · [English](README.md)

## Install

Debian or Ubuntu with systemd is recommended. Point the domain’s A record at the VM. Allow TCP 80 for certificate issuance and renewal and the selected ports (UDP 443) in both cloud and host firewalls.

On GCP, “Allow HTTPS traffic” opens TCP 443. Allow UDP 443 separately for HY2, or UDP 8443 if selected.

Choose one command. Replace the domain, email and example passwords. Keep the space after `--`.

**Install HY2 on UDP 443**

```bash
curl -fsSL https://raw.githubusercontent.com/sxmad/hysteria2-installer/main/install.sh | sudo bash -s -- hy2.example.com you@example.com
```

**Use UDP 8443 and import existing passwords**

```bash
curl -fsSL https://raw.githubusercontent.com/sxmad/hysteria2-installer/main/install.sh | sudo bash -s -- hy2.example.com you@example.com --port 8443 --add-pass "001234,abc789"
```

Remove `--port 8443` to import passwords on the default port. To install both protocols, use the [unified installer](https://github.com/sxmad/mofatizi-installer).

## Passwords and QR codes

Each new service generates its own 16-character random password. Use `--add-pass "001234,abc789"` to keep old passwords too (6–128 letters, digits or `._-`, leading zeros preserved). Arguments may appear in shell history. Alternatively, use `--password-file /root/passwords.txt` with one entry per line and mode `600`.

**Append passwords without duplicates or replacing existing ones**

```bash
curl -fsSL https://raw.githubusercontent.com/sxmad/hysteria2-installer/main/install.sh | sudo bash -s -- add-password --add-pass "xyz789,abc123"
```

**Refresh all Shadowrocket links and QR codes**

```bash
curl -fsSL https://raw.githubusercontent.com/sxmad/hysteria2-installer/main/install.sh | sudo bash -s -- passwords
```

- **HY2** saves links in `/root/hysteria2-DOMAIN.txt`. Edit `/etc/hysteria/passwords.txt` for multiple passwords, one per line. New logins read the updated list. For a single password edit `/etc/hysteria/config.yaml` and run `sudo systemctl restart hysteria-server`.

Links and QR codes use only the configured hostname as the node label (e.g. `hk0.mofatizi.com`). Each user has a separate PNG. Refresh the exports after manual edits.

## Checks and maintenance

**Check local services, listeners, authentication and outbound forwarding**

```bash
curl -fsSL https://raw.githubusercontent.com/sxmad/mofatizi-installer/main/install.sh | sudo bash -s -- check hy2
```

The checks above use the unified installer. To restart or update the core, replace `status` below with `restart` or `update`.

```bash
curl -fsSL https://raw.githubusercontent.com/sxmad/hysteria2-installer/main/install.sh | sudo bash -s -- status
```

**Move HY2 to UDP 8443, keeping passwords and certificates**

```bash
curl -fsSL https://raw.githubusercontent.com/sxmad/hysteria2-installer/main/install.sh | sudo bash -s -- set-port --port 8443
```

Allow the new port first. Use `--port 443` to restore the default. A running service restarts when its port changes. Update the client port or scan the new QR code.

## Reinstall

Omit password options on reinstall to reuse managed passwords. Explicit credentials replace the list. Repeat any custom port and `--acme-webroot` options.

**Reinstall on the default port**

```bash
curl -fsSL https://raw.githubusercontent.com/sxmad/hysteria2-installer/main/install.sh | sudo bash -s -- install --domain hy2.example.com --email you@example.com --port 443 --yes
```

## Uninstall

**Save any passwords you need first.** Removal deletes the service and configuration and leaves DNS and firewall rules unchanged.

- HY2 archives configuration, managed credentials and current-domain exports in `/var/backups/hysteria2-installer/`. Fresh installs do not import them.

**Remove HY2 only**

```bash
curl -fsSL https://raw.githubusercontent.com/sxmad/hysteria2-installer/main/install.sh | sudo bash -s -- uninstall --yes
```

<details>
<summary>More details · Certificates, options, migration and troubleshooting</summary>

The first switch to multiple passwords restarts the running service and enables [command authentication](https://v2.hysteria.network/docs/advanced/Full-Server-Config/#command-authentication). The password briefly appears in local helper arguments.

## Coexistence and ports

| Function | Port | Notes |
|---|---|---|
| Hysteria proxy / HTTP/3 page | UDP `--port`, default 443 | 8443 and other values from 1–65535 are accepted. |
| Certificate issuance and renewal | TCP 80 | Independent of the UDP port; keep allowed after installation. |
| Ordinary HTTPS page | Off by default | Enable with `--https-port PORT`; TCP 80 is reserved. |
| Trojan alongside Hysteria | Its chosen TCP port | TCP 443 and UDP 443 can coexist. |

Fresh installations do not reserve TCP 443. These combinations work without stopping the other protocol:

- Trojan TCP 443 + Hysteria UDP 8443.
- Trojan TCP 8443 + Hysteria UDP 443.
- Trojan TCP 443 + Hysteria UDP 443.

Port checks distinguish TCP from UDP and reject another process using the **same transport and port**. No other service is stopped to free a port. GCP's “Allow HTTPS traffic” checkbox does not automatically allow UDP or TCP 8443.

**Legacy installations:** revision 2026-10-18.1 and earlier used built-in TLS-ALPN on TCP 443 and normally served an HTTPS page there. `update` preserves that existing configuration. When adding Trojan to such a VM, choose an unused TCP port such as 8443. To free legacy TCP 443, explicitly reinstall Hysteria with its original domain, UDP port and password using this new installer; this changes its certificate management and may briefly interrupt Hysteria. There is no silent migration or automatic shutdown of the existing protocol.

## Static page

The local page contains `asdfq` and uses English HTML metadata. By default it is served through HTTP/3 on the Hysteria UDP port; ordinary TCP HTTPS browser access is not enabled.

For an ordinary HTTPS page, explicitly choose an unused TCP port and allow it in the firewall:

```bash
sudo bash install.sh install \
  --domain hy2.example.com \
  --email you@example.com \
  --port 8443 \
  --https-port 9443
```

The page is then `https://hy2.example.com:9443/`. `--no-masquerade` omits the page and cannot be combined with `--https-port`. A working page alone does not prove proxy authentication or public UDP reachability.

## Options

| Option | Behavior |
|---|---|
| `--domain DOMAIN`, `--email EMAIL` | Required identity, prompted when omitted. |
| `--port PORT` | UDP proxy port, default 443. |
| `--https-port PORT` | Optional TCP HTTPS page; 0 disables it. Default 0; TCP 80 is reserved. |
| `--password-stdin` | Read the original/custom password, 6–128 letters, digits, `.`, `_`, `-`. Empty input is rejected. |
| `--version v2.x.y` | Request a specific stable Hysteria 2 core. |
| `--no-masquerade` | Omit the local HTTP/3/HTTPS page. |
| `--yes` | Confirm replacement of this protocol's existing config. |
| `--help` | Show help. |

The unified installer skips existing configurations unless `--reinstall` is supplied. To move VMs without editing client configuration, keep domain/SNI, UDP port and password, point the A record to the new VM, and obtain a valid certificate. DNS caching/reconnection can cause an interruption.

## Certificates and renewal

New installs use `lego` HTTP-01, then configure Hysteria with `/etc/hysteria/cert.pem` and `/etc/hysteria/key.pem`. The private key is readable by the service group, not the public. The independent account/certificate cache is `/var/lib/hysteria/lego`.

`hysteria-cert-renew.timer` checks daily with randomized delay; it renews within 30 days of expiry. Issuance and renewal share `/run/lock/trojan-cert-renew.lock` with the Trojan installer. This existing lock name also coordinates with older Trojan renewal jobs without changing their configuration. Do not delete the lock file while either protocol is operating.

Renewal checks hostname, expiry and the certificate/key match before deployment. Invalid or failed ACME requests retain the deployed files. A cached renewed certificate is redeployed after a previous copy failure. Hysteria reads certificate files on new handshakes, so renewal does **not** restart the proxy. No periodic proxy restart is installed.

```bash
sudo systemctl status hysteria-cert-renew.timer --no-pager
sudo journalctl -u hysteria-cert-renew.service --since '7 days ago' --no-pager
```

HTTP-01 needs public TCP 80 regardless of `--port`. A timeout/refusal prints actionable DNS/firewall diagnostics and stops. The installer does not modify GCP or host firewall rules, stop another web server, or bypass certificate validation.

## Verification and Shadowrocket

Installation checks the current service process's UDP listener, the optional TCP HTTPS listener, and startup logs. It then runs a real temporary Hysteria client and requires HTTPS Google HTTP 204 through SOCKS5 before exporting credentials/QR. The temporary client and files are cleaned up. Public GCP UDP ingress and your actual Shadowrocket route still need an external client test.

Import the new QR or URI. Check Hysteria2, the selected **UDP port**, password, and SNI/Peer matching the certificate domain. A UDP-forwarding switch controls forwarded application UDP, not Hysteria's outer QUIC transport.

```bash
sudo systemctl status hysteria-server.service --no-pager
sudo journalctl -b -u hysteria-server.service --since '10 minutes ago' --no-pager
sudo ss -H -lunp 'sport = :8443'
```

## Update and operation

Download the current installer, then:

```bash
sudo bash install.sh update
sudo bash install.sh status
# Also supported: start, stop, restart
```

`update` preserves configuration, password, certificate mode, custom UDP/TCP page ports, and whether the service was stopped or running. It updates the core and managed recovery policy; it does not migrate old TLS-ALPN configurations to HTTP-01. Publishing repository changes alone does not update VMs.

The managed drop-in `/etc/systemd/system/hysteria-server.service.d/20-hysteria2-installer.conf` applies `Restart=on-failure`, `RestartSec=5s`, memory accounting, and at most 5 starts in 300 seconds. A manual stop stays stopped. After repeated failures hit the limit, fix the cause and run `systemctl reset-failed hysteria-server.service` followed by `systemctl start hysteria-server.service`. Unknown administrator drop-ins are preserved.

## Long-running memory

The installer exits; long-running memory belongs to the Hysteria core. No fixed memory ceiling, scheduled daily restart, kernel TCP BBR tuning, Nginx, Docker or third-party masquerade proxy is installed. Hysteria's own QUIC BBR is configured. Normal buffer/load fluctuations are not proof of a memory leak, and functional tests do not prove leak-free operation over days.

Collect samples across comparable load/idle periods for 24–72 hours before deciding on a restart:

```bash
sudo systemctl show hysteria-server.service \
  -p MainPID -p MemoryCurrent -p MemoryPeak -p NRestarts -p Result
proxy_pid=$(systemctl show hysteria-server.service -p MainPID --value)
ps -p "$proxy_pid" -o pid,etimes,rss,%mem,cmd
free -h
sudo journalctl -k --since '24 hours ago' | grep -Ei 'oom|out of memory|killed process'
df -h / /var/log
```

RSS is KiB; cgroup memory is bytes and can include more than process RSS. Journald/disk growth is separate from heap growth. Retain version, workload, uptime, samples and redacted logs. Upgrade a known affected core when an upstream fix exists; arbitrary restart schedules or memory limits do not repair a leak and may interrupt connections.

## Uninstall and tests

`sudo bash install.sh uninstall` removes HY2 and its renewal timer, leaving Trojan, the shared lock and files or users of unknown ownership untouched. The configuration, managed password list and current domain’s links and QR codes are archived under `/var/backups/hysteria2-installer/`. New installs do not import these backups automatically. No VM reboot is required.

```bash
bash test_startup.sh
python3 test_service_policy.py
python3 test_coexist.py
HYSTERIA_TEST_BINARY=/path/to/hysteria bash test_proxy.sh
# Disposable systemd host only:
sudo env HYSTERIA_TEST_SYSTEMD=1 bash test_service_systemd.sh
```

Tests cover startup, port separation, custom config/update, HTTP-01 locking, real certificate fixtures, renewal failures/retries, actual TLS/authentication/forwarding, and systemd recovery. The unified repository additionally tests real Trojan/Hysteria coexistence in both start orders. They do not replace public ACME/GCP/Shadowrocket deployment checks or a multi-day soak test.

References: [Hysteria configuration](https://v2.hysteria.network/docs/advanced/Full-Server-Config/) · [HTTP-01](https://letsencrypt.org/docs/challenge-types/#http-01-challenge)

## Existing website on TCP 80

Older Trojan stacks may run Nginx/Apache on TCP 80. A different **proxy** port does not resolve this certificate challenge conflict. First identify the listener:

```bash
sudo ss -ltnp 'sport = :80'
```

Add `--acme-webroot /actual/website/root` to the install command only after the existing HTTP server serves `http://YOUR_DOMAIN/.well-known/acme-challenge/TOKEN` from `/actual/website/root/.well-known/acme-challenge/TOKEN`. The path must be an existing absolute directory; the installer does not guess `/var/www/html`, reconfigure a web server, or stop it. Public TCP 80 is still required. An existing virtual host can redirect or reject a new hostname, so an existing directory alone is insufficient.

This mode is saved in the generated renewal script. Keep that directory, HTTP route and permissions working for future renewal. Only new public challenge files/directories use readable permissions; existing website permissions are not changed. ACME account/private key storage remains private. `update` does not retrofit certificate options; reinstall to change certificate mode. Omit password options to keep the list on a managed installation.

See the [existing HTTP server and recovery guide](https://github.com/sxmad/mofatizi-installer#existing-http-server-on-port-80) for webroot setup and recovery after an incomplete install. Do not temporarily stop a web server merely to pass installation: unattended renewal would hit the same conflict later.

Additional regression test: `python3 test_webroot.py`. It exercises issuance and renewal argument/permission handling through a real local HTTP server with a simulated CA client; public ACME still requires a deployment check.

</details>
