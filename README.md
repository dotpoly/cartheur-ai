# cartheur.ai

The editorial home of the Cartheur AI constellation: its thesis, connected directions, shared commitments, and current work.

## Deployment

This is a dependency-free static site hosted on `toys-server`. Its root-level structure intentionally matches the other static sites: `index.html`, `assets/`, crawler metadata, and `deploy/`. A dedicated unprivileged systemd service polls GitHub `main` every 15 minutes and atomically switches the Nginx document root to the new release.

See [deploy/deployment.md](deploy/deployment.md) for the one-time host setup. After that, a push to `main` is live within 15 minutes. To publish immediately, run `sudo systemctl start cartheur-ai-update.service` on the host.

## Local preview

Open `dist/index.html` directly, or use the existing Nginx host.
