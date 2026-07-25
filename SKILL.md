---
name: cloudflare-tunnel
description: Cloudflare Tunnel (Argo Tunnel) setup for exposing local services without port forwarding. Covers cloudflared installation, tunnel creation, DNS routing, and systemd service configuration. Tailored for Ubuntu 24.04 / non-root user setups and Persian-speaking users who prefer concise technical instructions.
---

# Cloudflare Tunnel Setup

## Workflow Order (Critical)

1. Install cloudflared binary
2. `cloudflared tunnel login` → authorize zone → cert.pem downloaded
3. `cloudflared tunnel create <name>` → get tunnel UUID
4. Write `~/.cloudflared/config.yml`
5. `cloudflared tunnel route dns` or manual CNAME in Cloudflare dashboard
6. Test: `cloudflared tunnel run <name>`
7. Create systemd user service for auto-start

## Commands

### Install
```bash
wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -O ~/cloudflared
chmod +x ~/cloudflared
mkdir -p ~/.local/bin && mv ~/cloudflared ~/.local/bin/cloudflared
```

### Login (requires browser auth)
```bash
export HOME=&& /home/<USER>/.local/bin/cloudflared tunnel login
```
Leave running after browser authorization so cert downloads automatically. Poll `~/.cloudflared/cert.pem` to confirm success.

### Create tunnel
```bash
/home/<USER>/.local/bin/cloudflared tunnel create # Returns UUID like <TUNNEL-UUID>
```

### config.yml template
```yaml
tunnel: <UUID>
credentials-file: /home/<USER>/.cloudflared/<UUID>.json
ingress:
 - hostname: <subdomain>.<domain>
   service: http://127.0.0.1:<port>
 - service: http_status:404
```

If Cloudflare prechecks fail on UDP/QUIC but TCP works (Error 1033), force TCP:
```yaml
protocol: tcp
ingress:
 - hostname: <subdomain>.<domain>
   service: http://127.0.0.1:<port>
 - service: http_status:404
```

### Common troubleshooting
```bash
journalctl --user -u -e
```
- If origin is unreachable, switch `service` to `http://127.0.0.1:8787` rather than a LAN IP that might be stale or unreachable from the host.
- If Cloudflare returns 5xx, confirm `cloudflared route dns` succeeded and the CNAME shows **Proxied** (orange cloud).

### Route DNS (CLI)
```bash
/home/<USER>/.local/bin/cloudflared tunnel route dns dashboard.<YOUR-DOMAIN>
```

### Systemd user service
```bash
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/cloudflared.service <<'EOF'
[Unit]
Description=Cloudflare Tunnel
After=network.target

[Service]
Type=simple
Environment="PATH=/home/<USER>/.local/bin:/usr/bin:/bin"
ExecStart=/home/<USER>/.local/bin/cloudflared tunnel run Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now cloudflared
systemctl --user status cloudflared
```

## Pitfalls

- `cloudflared tunnel login` must stay running after browser auth so cert.pem downloads. If you close it early, cert won't save and every subsequent command fails with "Cannot determine default origin certificate path."
- `HOME` affects cert location. If running under cron/systemd, set `Environment="HOME="` in the service unit.
- `sudo -S` password piping is blocked on this host. Run services as user `hp` via systemd --user, not root.
- If you see "Command not found", use the full path `/home/<USER>/.local/bin/cloudflared` or export PATH.
- DigitalPlat FreeDomain nameservers (`ns1/2.digitalplat.net`) must be replaced with Cloudflare nameservers in the DigitalPlat panel **before** DNS records work.
- Do NOT press "Continue to Activation" in Cloudflare until the tunnel is fully running and tested locally. Otherwise tests will fail while DNS points to Cloudflare but origin has no live tunnel.
- Tunnel name collisions: if `cloudflared tunnel create` fails with "tunnel with name already exists" but `tunnel list` does not show it, the name is still reserved in Cloudflare's API. Create with a different name (`` instead of reusing ``).
- CNAME already exists error (`code 1003`): this means a stale record for the same hostname points to another tunnel. Fix by deleting the old tunnel (`cloudflared tunnel delete <old> --force`), creating a new tunnel with a fresh name, then running `tunnel route dns` for the new tunnel.
- Only one tunnel can own a hostname. Use `cloudflared tunnel route dns <name> <hostname>` to reassign. If a stale mapping exists, the CLI will warn it is already configured.
- Error 1033 / tunnel not resolving: first check `cloudflared tunnel info <name>`; if it reports no active connection, run `tunnel run` interactively to see prechecks. If UDP/QUIC and TCP prechecks both fail but local origin works on localhost, the host network is blocking tunnel egress. The user should recheck from a different network or later. In that case, keep the local dashboard accessible via LAN/Tailscale.
- **External network blocking**: If tunnel connects (shows active connections in `tunnel info`) but external HTTPS requests return 530/empty, the user's ISP/router may block Cloudflare edge IPs (QUIC/UDP 443 and TCP 443). Test from a different network (mobile hotspot) or use Tailscale Funnel instead.
- **Port conflicts from Docker**: Check `docker ps` for containers auto-binding ports (e.g., `dashdot` on 8000). Stop/remove them before starting local services.
- **Tailscale-bound services**: Services like Hermes Agent may only bind to Tailscale IP (`<YOUR-TAILSCALE-IP>:9119`), not `0.0.0.0`. In config.yml, use the Tailscale IP for `service:` target.
- **Multiple hostnames in one tunnel**: Use ordered ingress rules in config.yml. Put specific hostnames first, catch-all `http_status:404` last. Each hostname needs its own `cloudflared tunnel route dns` call.

