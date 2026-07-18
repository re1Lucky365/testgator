# Deploying TestGator on a single Docker host

This guide walks through running TestGator on a single server with plain Docker (no Swarm, no Kubernetes), using the published images:

- `ghcr.io/arkdevuk/testgator-client` — the web app
- `ghcr.io/arkdevuk/testgator-server` — the API

Always use a pinned version tag (`X.Y.Z`), not `latest`.

> If `ghcr.io/arkdevuk/testgator-server` isn't available as a published image yet, build it yourself: `docker build -t ghcr.io/arkdevuk/testgator-server:1.0.0 -f docker/Dockerfile --target frankenphp_prod .` from the `testgator_server` repo.

This example includes a small Caddy container in front of both services to get free, automatic HTTPS for your domains — you only need to point DNS at the server and it takes care of certificates itself.

## What you need first

- A server with Docker and Docker Compose installed.
- A PostgreSQL 16 database, reachable from the server (can run on the same machine, or elsewhere).
- An S3-compatible bucket for file uploads (AWS S3, MinIO, etc.) — required, TestGator needs this to store uploaded files and images.
- A domain name for the app and one for the API (e.g. `app.example.com` and `api.example.com`), both pointed at this server's IP.
- Ports 80 and 443 open on the server.
- An SMTP server or email provider, for account emails.

## 1. Create the signing key

TestGator needs an RS256 key pair to sign login sessions. Generate one next to your compose file:

```bash
mkdir -p jwt_prod
openssl genrsa -out jwt_prod/testgator.key 4096
openssl rsa -in jwt_prod/testgator.key -pubout -out jwt_prod/testgator.pub
```

`example.compose.yaml` mounts this folder straight into the server container — on a single trusted host, there's no need for anything fancier than a folder mount. Just make sure `jwt_prod/` isn't world-readable and isn't committed anywhere. If it's ever lost or rotated, everyone gets logged out.

## 2. Configure the server

Set these on the `server` service in `example.compose.yaml`:

| Variable | Example | Notes |
|---|---|---|
| `APP_ENV` | `prod` | |
| `APP_SECRET` | random 32+ character string | |
| `APP_URL` | `https://api.example.com` | |
| `SERVER_NAME` | `:80` | plain HTTP internally — the Caddy container in front handles public HTTPS |
| `DATABASE_URL` | `postgresql://user:pass@host:5432/dbname?serverVersion=16&charset=utf8` | |
| `TRUSTED_PROXIES` | `0.0.0.0/0` | safe here since the proxy is on the same private Docker network |
| `TRUSTED_HOSTS` | regex matching your API domain | |
| `CORS_ALLOW_ORIGIN` | regex matching your app domain | |
| `APP_AUTH_MODE` | `db` or `ldap` | `db` = accounts stored in TestGator itself; `ldap` = your existing directory |
| `LDAP_*` | — | only needed if `APP_AUTH_MODE=ldap`: `LDAP_QUERY_STRING` (use `ldaps://`), `LDAP_BASE_DN`, `LDAP_ADMIN_UID`, `LDAP_ADMIN_PASSWORD`, `LDAP_MUST_HAVE_GROUP` |
| `FILE_STORAGE_MODE` | `bucket` | required — this is the only storage mode that actually works right now |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`, `AWS_ENDPOINT` | your S3 provider's credentials | works with AWS S3, MinIO, or anything S3-compatible |
| `AWS_BUCKET`, `PUBLIC_URL_BUCKET` | private bucket + its public URL | for tester uploads and attachments |
| `AWS_PUBLIC_BUCKET`, `PUBLIC_URL_PUBLIC_BUCKET` | public bucket + its public URL | for avatars and project images — a second bucket is required |
| `MAILER_DSN` | `smtp://user:pass@host:587` | |
| `MAILER_SENDER_ADDRESS` | `noreply@example.com` | |
| `SENTRY_DSN` | — | optional, leave blank to skip error reporting |

## 3. Point the app at your API

Set `VITE_API_URL` on the `client` service to your API's public URL (e.g. `https://api.example.com`). No rebuild needed — this is read when the container starts, so changing it later is just:

```bash
docker compose -f example.compose.yaml up -d --force-recreate client
```

## 4. Point the proxy at your domains

Edit `Caddyfile` and replace `app.example.com` / `api.example.com` with your real domains — that's all it needs.

## 5. Deploy

```bash
docker compose -f example.compose.yaml up -d
```

Database setup happens automatically: the server sets up its tables the first time it starts against an empty database. Caddy will request and renew HTTPS certificates for both domains on its own the first time it starts, as long as DNS is already pointed at the server.

## Things to know

- File uploads need the S3 bucket setup described above — there's currently no option to store files on local disk.
- Realtime/live updates aren't available in this version — everything works, but the UI doesn't push live changes to open tabs.
- If you use LDAP login, expect slightly lower throughput under heavy load than a typical PHP app — this is a known trade-off with the current server setup.
- This is a single instance of each service, on a single machine — updating means briefly restarting a container (`docker compose pull && docker compose up -d`), and there's no automatic failover if the machine goes down. Fine for small teams; for zero-downtime updates or high availability, see the Docker Swarm or Kubernetes guides instead.
