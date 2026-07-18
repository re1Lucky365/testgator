# Deploying TestGator on Kubernetes

This guide walks through running TestGator on a Kubernetes cluster using the published images:

- `ghcr.io/arkdevuk/testgator-client` — the web app
- `ghcr.io/arkdevuk/testgator-server` — the API

Always use a pinned version tag (`X.Y.Z`), not `latest`.

> If `ghcr.io/arkdevuk/testgator-server` isn't available as a published image yet, build it yourself: `docker build -t ghcr.io/arkdevuk/testgator-server:1.0.0 -f docker/Dockerfile --target frankenphp_prod .` from the `testgator_server` repo, then push it to a registry your cluster can pull from.

This example assumes an nginx ingress controller and cert-manager for TLS — swap the annotations in `example.yaml` for whatever your cluster uses.

## What you need first

- A Kubernetes cluster with an ingress controller set up.
- A PostgreSQL 16 database, reachable from the cluster.
- An S3-compatible bucket for file uploads (AWS S3, MinIO, etc.) — required, TestGator needs this to store uploaded files and images.
- A domain name for the app and one for the API (e.g. `app.example.com` and `api.example.com`).
- An SMTP server or email provider, for account emails.
- `kubectl` configured against your cluster.

## 1. Create the signing key

TestGator needs an RS256 key pair to sign login sessions. Generate one:

```bash
mkdir -p jwt_prod
openssl genrsa -out jwt_prod/testgator.key 4096
openssl rsa -in jwt_prod/testgator.key -pubout -out jwt_prod/testgator.pub
```

Store it as a Kubernetes secret:

```bash
kubectl create secret generic testgator-jwt \
  --from-file=testgator.key=jwt_prod/testgator.key \
  --from-file=testgator.pub=jwt_prod/testgator.pub
```

`example.yaml` mounts this secret directly at the path the app expects, so no extra setup is needed on the container side. Keep the `testgator.key` file itself somewhere safe outside the cluster. If it's ever lost or rotated, everyone gets logged out.

## 2. Configure the server

Everything below goes into the `testgator-server-env` secret in `example.yaml` (most of these are credentials anyway, so it's kept as one secret rather than splitting out a config map):

| Variable | Example | Notes |
|---|---|---|
| `APP_ENV` | `prod` | |
| `APP_SECRET` | random 32+ character string | |
| `APP_URL` | `https://api.example.com` | |
| `SERVER_NAME` | `https://api.example.com` | |
| `DATABASE_URL` | `postgresql://user:pass@host:5432/dbname?serverVersion=16&charset=utf8` | |
| `TRUSTED_PROXIES` | CIDR of your ingress/load balancer | |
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

Set `VITE_API_URL` on the `client` deployment in `example.yaml` to your API's public URL (e.g. `https://api.example.com`). No rebuild needed — this is read when the container starts, so changing it later is just:

```bash
kubectl set env deployment/testgator-client VITE_API_URL=https://api.example.com
```

## 4. Deploy

Copy `example.yaml` from this directory, fill in your domains and credentials, then:

```bash
# one-time setup
kubectl create secret generic testgator-jwt \
  --from-file=testgator.key=jwt_prod/testgator.key \
  --from-file=testgator.pub=jwt_prod/testgator.pub

# deploy everything
kubectl apply -f example.yaml
```

Database setup happens automatically: the server sets up its tables the first time it starts against an empty database.

## Things to know

- File uploads need the S3 bucket setup described above — there's currently no option to store files on local disk.
- Realtime/live updates aren't available in this version — everything works, but the UI doesn't push live changes to open tabs.
- If you use LDAP login, expect slightly lower throughput under heavy load than a typical PHP app — this is a known trade-off with the current server setup.
- Run at least 2 replicas of the server (already set in `example.yaml`) so a rolling update or a restart never causes downtime.
