# cartheur.ai

`cartheur.ai` is the editorial home of the Cartheur Research constellation. It holds the shared thesis: intelligence should be local, understandable, repairable, and shaped around the lives it enters.

It is the map rather than a product catalogue. It connects two directions of work:

- Sovereign computing, including Volatco and Polysance.
- Humane artificial companions, including emotive.toys and Animamea.

The site makes the commitments behind that work visible: local agency, visible limits, repairability, evidence over performance, and human relationships remaining primary.

## Deployment

This is a dependency-free static site hosted on `toys-server`. Its root-level structure intentionally matches the other static sites: `index.html`, `assets/`, crawler metadata, and `deploy/`. A dedicated unprivileged systemd service polls GitHub `main` every 15 minutes and atomically switches the Nginx document root to the new release.

See [deploy/deployment.md](deploy/deployment.md) for the one-time host setup. After that, a push to `main` is live within 15 minutes. To publish immediately, run `sudo systemctl start cartheur-ai-update.service` on the host.

## Local preview

Open `index.html` directly, or use the existing Nginx host.
