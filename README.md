# CPD Hub Backend

[![CI](https://github.com/Bereke1t2/cpd-hub-backend/actions/workflows/ci.yml/badge.svg)](https://github.com/Bereke1t2/cpd-hub-backend/actions/workflows/ci.yml)

REST API for [CPD Hub](https://github.com/Bereke1t2/cpd-hub), a Flutter app for a competitive programming club. Written in Go with Gin and PostgreSQL.

## What it does

- **Accounts**: signup, login and refresh tokens (JWT, bcrypt).
- **Problems**: daily problem, likes, solved state per user, and bookmarks.
- **Contests**: pulls contests from Codeforces and Kontests, caches them, and refreshes them in the background.
- **Profiles**: rating history, activity heatmap, attendance and submissions.
- **Practice**: a review queue using SM-2 spaced repetition, and a list of problems to upsolve.
- **Learning**: topics, tracks, lessons and courses.
- **Streaks**: daily streaks, goals and problem ladders.

Login and signup are limited to 5 requests per minute per IP. Most write endpoints are limited to 30 per minute.

## Run it locally

You need Go 1.24+ and Docker.

```bash
git clone https://github.com/Bereke1t2/cpd-hub-backend.git
cd cpd-hub-backend

docker compose up -d --wait   # Postgres on port 5432
make migrate-up               # create the tables
make seed                     # load sample data
make run                      # API on http://localhost:8080
```

Create a user:

```bash
curl -X POST http://localhost:8080/api/auth/signup \
  -H 'Content-Type: application/json' \
  -d '{"fullName":"Alice Example","email":"alice@example.com","password":"secret123","confirmPassword":"secret123"}'
```

Use the token from the response for the other endpoints:

```bash
curl -H "Authorization: Bearer <token>" http://localhost:8080/api/problems/daily
```

The full API is described in [docs/openapi.yaml](docs/openapi.yaml). A running server also serves it at `/openapi.yaml`.

## Settings

Copy `.env.example` to `.env` to change these.

| Variable | Default | Notes |
| --- | --- | --- |
| `DATABASE_URL` | none | Required. Postgres connection string. |
| `JWT_SECRET` | a dev value | Must be set when `APP_ENV=production`. |
| `SERVER_ADDR` | `:8080` | |
| `APP_ENV` | `dev` | `dev`, `staging` or `production`. |
| `CORS_ORIGINS` | `*` | Comma-separated list. |
| `AUTO_MIGRATE` | `false` | Run migrations when the server starts. |

## Code layout

```
cmd/server               starts the API
cmd/migrate, cmd/seed    database tools
internal/domain          types and repository interfaces
internal/usecase         business logic
internal/infrastructure  Postgres, contest clients, JWT, config
internal/delivery        HTTP handlers, routes, middleware
migrations               SQL migrations
```

## Tests

```bash
make test
```

CI also runs the migrations and the integration tests against a real Postgres.

## Running in production

`/healthz` and `/readyz` are for health checks and `/metrics` is for Prometheus. Deploy and rollback steps are in the [runbook](docs/RUNBOOK.md).
