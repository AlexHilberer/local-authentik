# local-authentik

Central single sign-on (SSO) for a single-host homelab, based on [authentik](https://goauthentik.io/). Every service signs its users in here, either through native OpenID Connect (OIDC) or, for apps without sign-in support, through forward authentication at the reverse proxy. This repository holds the configuration only; the program is the upstream image `ghcr.io/goauthentik/server`.

## What it does

| Application | Integration | Notes |
|-------------|-------------|-------|
| Scheduler dashboard | Forward authentication (proxy provider, embedded outpost) | The app has no sign-in of its own |
| Song downloader | Forward authentication (proxy provider, embedded outpost) | `blueprints/homelab.yaml`; the app has no sign-in of its own |
| Container management UI | Native OIDC | Users are created on first sign-in |
| Exam trainer | Native OIDC | Admin rights by email allow-list in the app |
| Expense tracker | Native OIDC | Implemented in the app |
| SkillAtlas | Native OIDC | Implemented in the app; only the email allow-list of the app lets users in |
| LiteLLM (LLM gateway, admin UI) | Native OIDC | Generic SSO in LiteLLM; `blueprints/litellm.yaml`, only the group `homelab-admins` may sign in |
| Grafana (monitoring dashboards) | Native OIDC | Generic OAuth in Grafana; `blueprints/grafana.yaml`, only `homelab-admins` may sign in, as Grafana admin |
| What's up Docker (image update checks) | Native OIDC | `blueprints/wud.yaml`; only `homelab-admins` may sign in, as WUD admin |
| Jellyfin (media server) | OIDC through the community SSO plugin | `blueprints/jellyfin.yaml`; the plugin signs in users by `preferred_username` and reads the `groups` claim for access and admin rights, only `homelab-admins` may sign in |
| Quantum (web file server) | Native OIDC | `blueprints/quantum.yaml`; only `homelab-admins` may sign in, the group also grants admin rights |

All applications and their access policies are declared in `blueprints/`, so the setup is reproducible from the repository and a deploy applies changes automatically.

## How it works

- Two containers from the same image: `server` (UI and API) and `worker` (background tasks, blueprint application).
- State lives in a schema of the central PostgreSQL (see `central_postgres`) plus the volume `media`. There is no separate database container.
- Blueprints in `blueprints/` are mounted read-only and applied on start and whenever a file changes.
- Client secrets and the initial user password are never stored in the repository: blueprints read them with `!Env`, and the compose file passes them from the git-ignored `.env`.
- Access to each application is bound to a group (`homelab-admins`).
- A custom scope mapping reports verified email addresses, because authentik marks every address as unverified by default and some clients refuse those.
- The reverse proxy terminates HTTPS and forwards the SSO host to port 9100 of the host. For forward authentication, it calls the embedded outpost at `/outpost.goauthentik.io/auth/caddy` before proxying a request.

## Layout

| Path | Purpose |
|------|---------|
| `docker-compose.yml` | `server` and `worker` services |
| `blueprints/` | Groups, users, providers, applications, policy bindings and outpost (`homelab.yaml`, `litellm.yaml`, `jellyfin.yaml`, `quantum.yaml`, `grafana.yaml`, `wud.yaml`) |
| `blueprints/example-oidc-app.yaml.example` | Template for a new OIDC application |
| `docs/OIDC.md` | Endpoints, claims and registration steps for client applications |
| `.env.example` | Settings and secrets; copy to `.env` (git-ignored) |
| `.github/workflows/deploy.yml` | Deploys on push to `main` via a self-hosted runner |

## Configuration

| Variable | Meaning |
|----------|---------|
| `PG_PASS` | Password of the database role `authentik` |
| `AUTHENTIK_SECRET_KEY` | Signing key; generate with `openssl rand -base64 48` and never change it after the first start |
| `AUTHENTIK_BOOTSTRAP_PASSWORD`, `AUTHENTIK_BOOTSTRAP_EMAIL` | Initial admin (`akadmin`), used on the first start only |
| `ALEX_PASSWORD` | Password of the regular admin user created by the blueprint |
| `*_CLIENT_SECRET` | One secret per OIDC client (`PORTAINER`, `CERTPREPPER`, `EXPENSE_TRACKER`, `SKILLATLAS`, `LITELLM`, `JELLYFIN`, `QUANTUM`, `GRAFANA`, `WUD`) |
| `AUTHENTIK_PORT` | Host port of the web UI (default `9100`) |
| `AUTHENTIK_TAG` | Pinned authentik release |

## Run

Create the role and schema first (`central_postgres/scripts/create-project.sh authentik`). authentik opens more connections than the default role limit allows and runs `CREATE SCHEMA IF NOT EXISTS` at startup, so two one-time statements are needed:

```sql
ALTER ROLE authentik CONNECTION LIMIT 100;
GRANT CREATE ON DATABASE central TO authentik;
```

Then:

```bash
cp .env.example .env     # fill in the secrets
docker compose up -d
```

Sign in as `akadmin` with `AUTHENTIK_BOOTSTRAP_PASSWORD`.

## Add an application

1. Copy `blueprints/example-oidc-app.yaml.example` to `blueprints/<name>.yaml` (or add entries to `homelab.yaml`) and set slug, name and redirect URI.
2. Add `<NAME>_CLIENT_SECRET` to `.env` and to the environment of `server` and `worker` in `docker-compose.yml`.
3. Deploy. The application, provider and binding exist afterwards; configure the client with the values from [`docs/OIDC.md`](docs/OIDC.md).

## Operations

- Update: change `AUTHENTIK_TAG` and run `docker compose up -d`; authentik migrates its database on start. Take a database backup first.
- Re-apply blueprints manually: `docker compose exec worker ak apply_blueprint /blueprints/custom/homelab.yaml`.
- Containers on the same host cannot resolve names from the local DNS zone. Clients that call the SSO host from inside a container need `extra_hosts: ["<sso-host>:host-gateway"]` (see `docs/OIDC.md`).
