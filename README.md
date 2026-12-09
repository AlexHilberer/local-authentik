# local-authentik

Homelab setup of [authentik](https://goauthentik.io/): user management and central single sign-on (SSO) for the homelab. Reachable at **https://auth.hilberer.dev**. This repository holds the configuration only; the program is the upstream image `ghcr.io/goauthentik/server`.

authentik is not used yet. Intended use: every service that can sign users in through OIDC or SAML uses it. CertPrepper and Expense-Tracker keep their own sign-in. How a project connects is in [`docs/OIDC.md`](docs/OIDC.md).

## Files

| File | Purpose |
|------|---------|
| `docker-compose.yml` | `postgresql` (own database for authentik), `server` (UI and API on host port 9100) and `worker` |
| `.env.example` | `PG_PASS`, `AUTHENTIK_SECRET_KEY`, `AUTHENTIK_BOOTSTRAP_PASSWORD`; copy to `.env` (git-ignored) |
| `blueprints/` | Declarative configuration, mounted read-only at `/blueprints/custom`; every `*.yaml` is applied on start and when it changes |
| `blueprints/example-oidc-app.yaml.example` | Template for an OIDC application; copy to `<project>.yaml` and edit |
| `docs/OIDC.md` | Endpoints, claims and registration steps for projects that sign in through authentik |
| `.github/workflows/deploy.yml` | Deploys on push to `main` through the runner of `local_github_actions_container` |

## Run

```bash
cp .env.example .env   # fill in all three secrets
docker compose up -d
```

The first start creates the admin user `akadmin` with `AUTHENTIK_BOOTSTRAP_PASSWORD`; sign in at https://auth.hilberer.dev/if/flow/initial-setup/ or https://auth.hilberer.dev.

## Notes

- The database is a dedicated PostgreSQL container (volume `database`), not `central_postgres`: authentik expects a whole database and its own roles. The volumes `database` and `media` hold all data; `AUTHENTIK_SECRET_KEY` must never change after the first start.
- Caddy (`local-caddy`) terminates HTTPS and forwards `auth.hilberer.dev` to host port 9100.
- Update: change `AUTHENTIK_TAG` (default 2026.11.0) and run `docker compose up -d`; authentik migrates its database itself. Back up the volume `database` first.
