# cartheur.ai deployment on toys-server

`cartheur.ai` follows the native static-site release pattern already used on `toys-server`: a dedicated unprivileged user polls GitHub every 15 minutes, extracts only approved public files into an immutable release directory, and atomically switches Nginx to that release.

## First deployment

Run the following privileged commands on `toys-server`:

```bash
sudo useradd --system --user-group --home-dir /var/lib/cartheur-ai --shell /usr/sbin/nologin cartheur-ai-deploy
sudo install -d -o cartheur-ai-deploy -g cartheur-ai-deploy -m 0755 /usr/local/lib/cartheur-ai

sudo install -o root -g root -m 0644 deploy/cartheur.nginx.conf /etc/nginx/sites-available/cartheur.ai
sudo ln -sfn /etc/nginx/sites-available/cartheur.ai /etc/nginx/sites-enabled/cartheur.ai

sudo install -o root -g root -m 0755 deploy/update-site.py /usr/local/lib/cartheur-ai/update-site.py
sudo install -o root -g root -m 0644 deploy/cartheur-ai-update.service /etc/systemd/system/cartheur-ai-update.service
sudo install -o root -g root -m 0644 deploy/cartheur-ai-update.timer /etc/systemd/system/cartheur-ai-update.timer

sudo systemctl daemon-reload
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl enable --now cartheur-ai-update.timer
sudo systemctl start cartheur-ai-update.service
```

Confirm the first release and its local Nginx route:

```bash
sudo systemctl status cartheur-ai-update.service --no-pager
curl -I -H 'Host: cartheur.ai' http://127.0.0.1:8082/
```

## Cloudflare Tunnel

The host's `cloudflared` service is token-managed, so do not replace `/etc/cloudflared/config.yml`. Add these two public hostnames to the existing tunnel in the Cloudflare dashboard, both targeting `http://127.0.0.1:8082`:

- `cartheur.ai`
- `www.cartheur.ai`

## Ongoing deployment

After the first setup, every push to GitHub `main` is picked up within 15 minutes. To publish immediately after a push:

```bash
sudo systemctl start cartheur-ai-update.service
```

If `deploy/update-site.py` itself changes, update the installed copy before starting the service:

```bash
sudo install -o root -g root -m 0755 deploy/update-site.py /usr/local/lib/cartheur-ai/update-site.py
sudo systemctl start cartheur-ai-update.service
```
