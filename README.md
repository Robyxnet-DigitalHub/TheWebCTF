# TheWebCTF
Hybrid cybersecurity learning platform powered by CTFd.

## Local development
Install Docker with Compose v2. Copy .env.example to .env and replace every secret placeholder with a unique random value. Run `docker compose up --build`. Open http://localhost:3000, http://localhost:8001/health and http://localhost:8000 to configure CTFd. Stop with `docker compose down`.

The initial scaffold is local-only; no authentication or player integration is implemented. Do not expose it publicly. The existing Botswana Recon archive is preserved; inspect it before distributing it to players.

See [architecture](docs/architecture.md) and [security](docs/security.md).
