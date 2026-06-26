# Infisical -- Viewport Deploy Overlay

Open-source secrets management / KMS and credential vault. Self-hosted via the
official Docker Compose path. This overlay is the Viewport deploy artifact only --
the Infisical source tree is upstream `Infisical/infisical` (tracked via the
`upstream` remote).

- Service sub-issue: #408 (Part of #404)
- Department project: **Secrets KMS and Credential Vault**
- Compose: `deploy/docker-compose.yml`
- Derived from upstream `docker-compose.prod.yml` on branch `main`.

## Images (pinned)

| Service | Image | Notes |
|---|---|---|
| backend | `infisical/infisical:v0.161.9` | Latest stable release (2026-06-26); Docker Hub tag confirmed. Stock compose ships `:latest` with an explicit "PIN THIS TO A SPECIFIC TAG" comment. |
| db | `postgres:14-alpine` | Official compose pin; backend is health-gated on it. |
| redis | `redis:7-alpine` | Stock compose uses bare `redis` (= `:latest`); pinned here. |

## Ports (internal only)

Backend listens on container port `8080`. This overlay uses `expose` only --
NO `ports:`, NO host publishing, NO `:80`/`:443`, no public subdomain, no DNS
(out of scope / gated this stage). Dokploy + Traefik reach the backend on the
internal `infisical` network. `db` (5432) and `redis` (6379) are never published.

## Required secrets (set in Dokploy env/secrets -- names only, never values)

- `ENCRYPTION_KEY` -- 16-byte hex (`openssl rand -hex 16`). **Back this up: without
  it, stored secrets are unrecoverable even from a DB restore.**
- `AUTH_SECRET` -- 32-byte base64 (`openssl rand -base64 32`).
- `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` -- Postgres creds; also
  interpolated into `DB_CONNECTION_URI` and the db healthcheck.
- `SITE_URL` -- absolute URL incl. protocol. For internal-only verification set
  to the internal access URL (depends on the chosen internal access path).

`DB_CONNECTION_URI` (`postgres://...@db:5432/...`) and `REDIS_URL`
(`redis://redis:6379`) are composed in the compose file from the above; internal
hostnames `db` / `redis` resolve on the `infisical` network. SMTP_* are optional
(email features off without them; sign-up/login/secret ops still work).
`TELEMETRY_ENABLED=false` is set (privacy).

## Persistence (mandatory)

- `pg_data` -> `/var/lib/postgresql/data` -- **holds all encrypted secrets; never delete.**
- `redis_data` -> `/data` -- cache/queue, regenerable.

## Networks / dependencies

Single user-defined bridge network `infisical` (all 3 services). Backend
`depends_on`: `db` (`service_healthy`) + `redis` (`service_started`).

## Deploy (when authorized -- NOT at the overlay stage)

Deploy ONLY on the NEW engine:
`DOCKER_HOST=unix:///var/run/docker-viewport.sock`, via Dokploy at
`http://194.163.153.171:3001/`, into the "Secrets KMS and Credential Vault"
project as a **Docker Compose** service (Git provider -> this fork, branch
`viewport/deploy`, compose path `deploy/docker-compose.yml`). The OLD engine
(default `/var/run/docker.sock`) is strictly read-only.

## Health verification (internal only, from the docker-viewport network)

- API status: `GET /api/status` on backend `:8080` -> 200.
- Verify against the container name `infisical-backend` on the `infisical`
  network (or the Dokploy/Traefik internal route), not a host port.
