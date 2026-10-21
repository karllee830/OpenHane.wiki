**English** · [简体中文](部署指南)

This guide is for people running their own server: deploying the OpenHane server from scratch, getting everyone connected, and then handling certificates, backups, upgrades and monitoring.

## 1. Preparation

**Server**: start with 1 vCPU / 1 GB of RAM. The bottleneck is usually **outbound bandwidth**, not CPU:

| Scenario | Estimated outbound bandwidth |
|---|---|
| 20 people, voice only (3 speaking at once on average) | about 3 Mbps |
| 20 people + one 1440p document share | about 41 Mbps |
| 10 people, all with cameras on | about 45 Mbps |

Each voice stream is about 55 kbps, so voice needs roughly "people speaking at once × (people − 1) × 55 kbps" of outbound bandwidth; screen shares and cameras add the bitrate each viewer receives. The control plane (sign-in, joining and leaving rooms, chat) handles thousands of online users on a single machine and is not a limiting factor.

**Ports** (the port number can be changed with `HANE_PORT`; the default 9800 is used below):

| Port | Protocol | Purpose | Required |
|---|---|---|---|
| 9800 | TCP | HTTPS: web client, client control connections | Yes |
| 9800 | UDP | Voice, video, screen sharing | Yes |
| 9801 | TCP | TCP fallback for media (used when a network blocks UDP) | Recommended |

On cloud servers, also allow these ports in the **security group**; changing the system firewall alone is not enough.

## 2. Deploying with Docker (recommended)

Images are published to the GitHub Container Registry as `ghcr.io/karllee830/openhane-server` and to Docker Hub as `karllee830/openhane-server` (amd64 / arm64; both are the same image). Tags: `:beta` is the latest public beta, `:<version>` (for example `:0.2.0`) is a fixed version, and once stable releases ship, `:<major>.<minor>` (for example `:0.2`) follows the latest fixes of that release line and `:latest` the newest stable release.

You can also build the image yourself from the repository root: `docker build -f server/Dockerfile -t openhane/server .`, then replace the image name below with `openhane/server`.

### 2.1 Linux: host networking (recommended)

Use [`deploy/docker-compose.yml`](https://github.com/karllee830/OpenHane/blob/main/deploy/docker-compose.yml):

```bash
mkdir openhane && cd openhane && cp /path/to/repo/deploy/docker-compose.yml .
```

```bash
docker compose up -d
```

Host networking gives the best UDP performance, and the server sees the machine's LAN and public addresses directly, so both LAN and internet users can connect.

### 2.2 Port mapping (Docker Desktop, NAS, etc.)

Use [`deploy/docker-compose.bridge.yml`](https://github.com/karllee830/OpenHane/blob/main/deploy/docker-compose.bridge.yml), or:

```bash
docker run -d --name openhane --restart unless-stopped \
  -p 9800:9800/tcp -p 9800:9800/udp -p 9801:9801/tcp \
  -v openhane-data:/data ghcr.io/karllee830/openhane-server:beta
```

Clients open media connections to the server address they entered (a LAN IP, a public IP or a domain name all work), so port mapping usually needs no extra settings. The only requirement is that **host ports match container ports** (9800 → 9800, 9801 → 9801): the media address follows the address the client entered, and the ports follow the server's ports.

The same applies to tunnels such as frp: keep the remote ports of the three forwards (9800/tcp, 9800/udp, 9801/tcp) the same as the local ports, and have clients enter the address of the forwarding server.

### 2.3 Data directory and runtime user

All data (database, certificates, backups, and the IPv6 location database if an admin downloads it) lives in `/data` inside the container. The compose files mount it from `./data` on the host, and the `docker run` command above uses a named volume (`openhane-data`). Docker creates a missing host directory as root, so the image takes care of ownership itself:

- The container starts as root; the program first changes the owner of `/data` to the runtime user, then **drops to that user** to run the service (UID / GID 65532 by default). The service itself never runs as root. Bind mounts owned by root and shared folders on a NAS work as they are.
- To have the data files owned by a particular user on your NAS (handy for backing up or browsing them on the host), set `PUID` / `PGID` to that user's IDs (find them with `id <username>` on the host), for example `PUID=1026` and `PGID=100`, which are common on Synology.
- Admin commands run with `docker exec openhane /openhane …` also drop privileges, so they never leave root-owned files in the data directory.
- If you set the runtime identity with `--user` or compose's `user:`, the program does not change ownership, and you must make sure the data directory is writable by that user. `PUID=0` keeps running as root (not recommended).
- Some mounts do not allow changing ownership (for example NFS with `root_squash`). In that case a warning is logged; if the directory is not writable by the runtime user, startup fails with a "data directory not writable" error that shows the current UID / GID. Adjust the directory permissions on the host as suggested.
- In certificate file mode, certificates and private keys stored outside `/data` must also be readable by the runtime user.

### 2.4 Without Docker: binary + systemd

Download the standalone binary for your platform (`openhane_*.tar.gz` / `.zip`) from [Releases](https://github.com/karllee830/OpenHane/releases), or build it yourself (requires Go 1.26 and Node 22 or later):

```bash
cd server && make build-full VERSION=1.0.0
```

```bash
sudo install -m 0755 bin/openhane /usr/local/bin/openhane
```

Then install the systemd unit following the instructions in [`deploy/openhane.service`](https://github.com/karllee830/OpenHane/blob/main/deploy/openhane.service). Data is stored in `/var/lib/openhane`; view logs with `journalctl -u openhane`.

## 3. First start

Check the logs (Docker: `docker logs openhane`; systemd: `journalctl -u openhane`). You will see a banner like this (the server currently prints it in Chinese):

```text
║  客户端连接地址:  203.0.113.10:9800
║  TLS 模式:       自签名（首次连接时客户端会自动记住指纹）
║  证书指纹:       SHA256:3q2+7w8K...Yf0=
║  ★ 管理员权限令牌（单次有效，请妥善保存）:
║      HANE-7F3K-9QX2-MZ8P-4LTA-H6WD
║  媒体端口:  UDP 9800 ✓  TCP 回退 9801 ✓  公网 IP: 203.0.113.10（STUN）
```

The lines are, in order: the address clients connect to, the TLS mode (self-signed; clients remember the fingerprint on first connection), the certificate fingerprint, the admin privilege token (single use, keep it safe), and the media ports with the detected public IP.

1. Connect to that address with any client and enter the admin token under "More → Use privilege token" to become an admin. The token works only once. While the server has no admin, a new token is printed on every start (the previous unused one is revoked).
2. Send the **certificate fingerprint** to everyone through another channel (for example a chat app). The default self-signed certificate relies on clients remembering the fingerprint on first connection to prevent man-in-the-middle attacks, so people can compare it when they first connect.
3. If you lose the token, generate a new one on the server: `docker exec openhane /openhane token create --role admin`.

**How clients connect**:

| Client | Address format |
|---|---|
| Desktop and mobile apps | `203.0.113.10` or `meet.example.com` (the default port 9800 can be omitted); if the port is not 9800, use `host:port` |
| Browser | Open `https://203.0.113.10:9800`. With a self-signed certificate, the browser first warns that the site is not secure and you need to proceed manually; to avoid this, see section 4 |
| Behind a reverse proxy | `meet.example.com` or `https://meet.example.com` (without a port, clients try 9800 first and then 443) |

## 4. Certificates (TLS)

| Mode | When to use | Settings |
|---|---|---|
| Self-signed (default) | Connecting by IP, on a LAN, mainly with desktop / mobile clients | Nothing to set. Clients remember the fingerprint on first connection and warn if it changes later |
| Certificate file | You already have a certificate (for example from certbot) | `HANE_TLS_MODE=file`, `HANE_TLS_CERT=…/fullchain.pem`, `HANE_TLS_KEY=…/privkey.pem` |
| Reverse proxy | You already use Caddy, Nginx or similar to handle HTTPS | `HANE_TLS_MODE=off`; see below |

- **Certificate file mode**: the service checks the certificate files every minute and switches to a renewed certificate automatically, with no restart needed. You can also send SIGHUP to reload immediately (systemd: `systemctl reload openhane`). Keep the existing private key when renewing if you can, so the fingerprint stays the same and clients do not show a warning.
- Automatic certificates (ACME) are not implemented yet. For now, to avoid browser warnings, use certbot with certificate file mode, or put Caddy in front as a reverse proxy (Caddy obtains certificates automatically).

### 4.1 Reverse proxy

Example configurations: [`deploy/Caddyfile`](https://github.com/karllee830/OpenHane/blob/main/deploy/Caddyfile) (Caddy) and [`deploy/nginx.conf`](https://github.com/karllee830/OpenHane/blob/main/deploy/nginx.conf) (Nginx). Key points:

- Set `HANE_TLS_MODE=off` and `HANE_TRUSTED_PROXIES=127.0.0.1/32` for OpenHane (needed to see clients' real IPs, so that bans and rate limits work correctly).
- If the domain is proxied through a CDN (for example Cloudflare's orange cloud), it resolves to the CDN's address and UDP cannot reach the server. Set `HANE_PUBLIC_HOST=<the server's real IP, or a domain not behind the CDN>`.
- The proxy only handles web pages and control connections (`/ws` and `/rtc` are both WebSockets; just forward all paths). **Media does not go through the proxy**: UDP 9800 and TCP 9801 must still be open to the internet.
- The proxy must pass on the original `Host` header (the domain clients entered): the server uses it to pick the media address. Caddy does this by default; Nginx needs `proxy_set_header Host $host;`, otherwise the server falls back to the STUN-detected public IP and local addresses, and media may fail to connect.
- With `HANE_TLS_MODE=off`, 9800/tcp serves plain HTTP. **Do not** expose it to the internet; allow access from the proxy only.
- Clients connect to `https://meet.example.com` (port 443). Entering just `meet.example.com` also works: without a port, clients try 9800 first and then 443.

## 5. Networking

- **Media address**: clients open media connections to the server address they entered, on the server's ports (UDP 9800, TCP 9801). The server also announces `HANE_PUBLIC_HOST` (or, if it is not set, the public IP detected via STUN) and the machine's interface addresses as alternatives. You usually do not need `HANE_PUBLIC_HOST`; it is only needed when signaling and media must use different addresses (for example when the domain is behind a CDN).
- **LAN-only deployment**: set `HANE_STUN_SERVERS=off` to skip external detection and use only local addresses.
- **Servers in mainland China**: the built-in STUN list already includes servers reachable from China; if detection still fails, specify servers with `HANE_STUN_SERVERS=host:port;host:port`.
- **Networks that block UDP** (some corporate networks): clients fall back to TCP 9801 automatically, as long as that port is open.
- **UDP works but is throttled** (some ISPs drop many packets and add huge latency as soon as traffic flows, so shared screens get blurrier and the resolution drops very low): screen sharing uses TCP 9801 by default (falling back to UDP when TCP cannot connect), while voice always uses UDP. In the server admin panel, "Video & sharing → Screen sharing transport" can be changed to "UDP first": UDP is used first and switches to TCP automatically on packet loss or high latency.
- **TCP tuning** (recommended; works better when media uses TCP): switch the server kernel to BBR + FQ and limit unsent data in the send buffer. Write the following to `/etc/sysctl.d/90-openhane-tcp.conf` and run `sysctl --system`:

  ```text
  net.core.default_qdisc = fq
  net.ipv4.tcp_congestion_control = bbr
  net.ipv4.tcp_notsent_lowat = 131072
  ```

  Network interfaces already in use need their queue replaced for this to take effect (for example `tc qdisc replace dev eth0 root handle 1: mq`). With Docker port mapping (bridge), containers do not inherit these two TCP settings from the host; add them in compose:

  ```yaml
      sysctls:
        net.ipv4.tcp_congestion_control: bbr
        net.ipv4.tcp_notsent_lowat: 131072
  ```
- **Many people sharing one outbound IP** (companies, schools): by default a single IP can open at most 60 connections per minute; raise this with `HANE_CONN_PER_MINUTE` for large groups.
- If you have connection problems, run `openhane diag` on the server (Docker: `docker exec openhane /openhane diag`) for connectivity and resource diagnostics.

## 6. Backup, restore and upgrades

- **Automatic backups**: one per day, stored under `backups/` in the data directory; 7 are kept by default (`HANE_BACKUP_KEEP`).
- **Manual backups** (also works while the service is running): `openhane backup --out /data/manual.db`.
- **Restore**: stop the service → delete `openhane.db-wal` and `openhane.db-shm` in the data directory if they exist → replace `openhane.db` with the backup file → start.
- **Upgrade**: switch to the new image or binary and restart. The database is migrated automatically at startup, with an automatic backup first. Downgrading across database versions is not supported; to downgrade, restore the backup taken before the upgrade.
- **On restart**: the service first tells online clients that the server is restarting; clients then reconnect automatically, usually after only a few seconds.

## 7. Monitoring

| Endpoint | Contents |
|---|---|
| `/healthz` | Process is alive (the Docker image includes a health check) |
| `/readyz` | Database and media engine are available |
| `/metrics` | Prometheus metrics: online sessions, online admins, rooms, media connections, successful / rejected handshakes, rate-limited connections, uptime and version. Requires `HANE_METRICS=true`; setting `HANE_METRICS_TOKEN` as well is recommended (send `Authorization: Bearer <token>`) |

Logs go to standard output (JSON with `HANE_LOG_FORMAT=json`); use `HANE_LOG_LEVEL=debug` for more detail.

## 8. All environment variables

All variables are optional. Environment variables are only used for deployment settings that must be fixed before startup; everyday settings such as the server name, password and bitrates are changed in the clients' server admin panel.

| Variable | Default | Description |
|---|---|---|
| `HANE_PORT` | `9800` | Main port (TCP: HTTPS / WSS; UDP: media) |
| `HANE_TCP_FALLBACK_PORT` | `9801` | TCP fallback port for media; `0` disables it |
| `HANE_PUBLIC_HOST` | Auto-detected | Additional media address to announce (domain or IP), also written into the self-signed certificate when it is first generated. Clients open media connections to the address they connected to by default, so this is usually not needed (see section 5) |
| `HANE_TLS_MODE` | `self-signed` | `self-signed` / `file` / `off` (see section 4) |
| `HANE_TLS_CERT` / `HANE_TLS_KEY` | | Certificate and private key paths for `file` mode |
| `HANE_TRUSTED_PROXIES` | | Trusted reverse proxy addresses or networks (comma-separated), used to determine real client IPs from `X-Forwarded-For` |
| `HANE_STUN_SERVERS` | Built-in public STUN list | Used to detect the public IP; deployments in mainland China can switch to STUN servers reachable there; `off` disables detection (LAN-only deployments) |
| `HANE_DATA_DIR` | `/data` | Data directory |
| `HANE_LOG_LEVEL` | `info` | `debug` / `info` / `warn` / `error` |
| `HANE_LOG_FORMAT` | `text` | `text` / `json` |
| `HANE_METRICS` | `false` | Enables `/metrics` |
| `HANE_METRICS_TOKEN` | | Bearer token required to access `/metrics` |
| `HANE_BACKUP_KEEP` | `7` | Number of daily automatic backups to keep; `0` disables automatic backups |
| `HANE_CONN_PER_MINUTE` | `60` | New connections allowed per IP per minute (IPv6 addresses count per /64); `0` means unlimited (raise it when many people share one outbound IP) |
| `HANE_SERVER_NAME` | `OpenHane` | Server name. A name set by an admin in the admin panel takes precedence; clearing it in the panel goes back to this value |
| `PUID` / `PGID` | `65532` in the image | When started as root, hand the data directory to this user and drop privileges to it (see 2.3); `0` keeps running as root. Linux only |

The server automatically respects the container's CPU limit and sets Go's memory limit to 80% of the cgroup memory limit, so no extra tuning is needed on small-memory VPSes.
