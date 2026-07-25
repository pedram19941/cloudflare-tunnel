# Proxy Routes via panel.<YOUR-DOMAIN>

## Pattern
Centralize all internal services behind the panel domain using Cloudflare Tunnel path-based ingress rules + Flask proxy redirects.

## Architecture
```
User → https://panel.<YOUR-DOMAIN>/agent → Cloudflare Tunnel (path /agent) → Hermes Agent (Tailscale <YOUR-TAILSCALE-IP>:9119)
User → https://panel.<YOUR-DOMAIN>/router → Cloudflare Tunnel (path /router) → 9Router (127.0.0.1:20128)
User → https://panel.<YOUR-DOMAIN>/webui → Cloudflare Tunnel (path /webui) → Hermes WebUI (127.0.0.1:8787)
User → https://panel.<YOUR-DOMAIN>/sys   → Cloudflare Tunnel (path /sys)   → System Perf (127.0.0.1:3001)
```

## Flask app.py — Proxy Routes
```python
# Proxy routes for internal services
@app.route('/agent')
@login_required
def proxy_agent():
    return redirect('http://agent.<YOUR-DOMAIN>:9119')

@app.route('/router')
@login_required
def proxy_router():
    return redirect('http://router.<YOUR-DOMAIN>:20128')

@app.route('/webui')
@login_required
def proxy_webui():
    return redirect('http://webui.<YOUR-DOMAIN>:8787')

@app.route('/sys')
@login_required
def proxy_sys():
    return redirect('http://sys.<YOUR-DOMAIN>:3001')
```

## Dashboard url fields (in app.py)
```python
apps = [
    {'id': 'hermes-agent', 'name': 'Hermes Agent', 'url': '/agent', ...},
    {'id': '9router', 'name': '9Router', 'url': '/router', ...},
    {'id': 'hermes-webui', 'name': 'Hermes WebUI', 'url': '/webui', ...},
    {'id': 'system-performance', 'name': 'System Performance', 'url': '/sys', ...},
]
```

## Cloudflare Tunnel config.yml — Path-based Ingress
```yaml
ingress:
  - hostname: panel.<YOUR-DOMAIN>
    service: http://127.0.0.1:8080  # main panel Flask app
  - hostname: panel.<YOUR-DOMAIN>
    path: /agent
    service: http://<YOUR-TAILSCALE-IP>:9119
  - hostname: panel.<YOUR-DOMAIN>
    path: /router
    service: http://127.0.0.1:20128
  - hostname: panel.<YOUR-DOMAIN>
    path: /webui
    service: http://127.0.0.1:8787
  - hostname: panel.<YOUR-DOMAIN>
    path: /sys
    service: http://127.0.0.1:3001
  - service: http_status:404
```

## Apply & Restart
```bash
# Edit config
vim ~/.cloudflared/config.yml

# Restart tunnel
pkill -f "cloudflared tunnel run panel"
nohup cloudflared tunnel run panel > /tmp/cloudflared-panel.log 2>&1 &
```

## Testing
```bash
# Test local panel proxy
curl -I http://127.0.0.1:8080/agent    # 302 redirect
curl -I http://127.0.0.1:8080/router   # 302 redirect
curl -I http://127.0.0.1:8080/webui    # 302 redirect
curl -I http://127.0.0.1:8080/sys      # 302 redirect

# Test public via Cloudflare
curl -I https://panel.<YOUR-DOMAIN>/agent   # 302
curl -I https://panel.<YOUR-DOMAIN>/router  # 307
curl -I https://panel.<YOUR-DOMAIN>/webui   # 200
curl -I https://panel.<YOUR-DOMAIN>/sys     # 200
```

## Notes
- Path matching in Cloudflare Tunnel is exact prefix. `/agent` matches `/agent` and `/agent/...` but not `/agentx`.
- Tailscale-bound services (Hermes Agent) use Tailscale IP `<YOUR-TAILSCALE-IP>` not `0.0.0.0`.
- Order matters in ingress: specific path rules BEFORE catch-all panel route.
- If tunnel shows active connections but external HTTPS returns 530/empty: ISP/router may block Cloudflare edge. Test from mobile hotspot.