# CLAUDE.md

## Project Overview

**gol** — A Go REST API built with Echo v5, PostgreSQL 18, and deployed on Fly.io. Clean architecture with repository pattern and dependency injection.

## Tech Stack

- **Language:** Go 1.25.6
- **Framework:** Echo v5
- **Database:** PostgreSQL 18 (Neon in prod, Docker locally) with pgx/v5
- **Migrations:** golang-migrate v4
- **Docs:** Swagger/Swaggo (build-tag gated)
- **Linting:** golangci-lint v2.8.0 (strict golden config)
- **Hot Reload:** Air v1.64.4
- **Load Testing:** k6
- **Deploy:** Fly.io (distroless container), GitHub Actions CI/CD

## Project Structure

```
backend/
  cmd/api/          Entry point (main.go, swagger.go)
  config/           Env-based config with caarlos0/env
  db/               PostgreSQL connection pool (pgxpool)
  server/           Echo router, middleware, health/version endpoints
  internal/users/   User module: handler → service → repo (interface) → repo_postgres
  responses/        Shared error response types
  .golangci.yml     Linter config (120 char line limit, goimports, golines)
  .air.toml         Hot reload config
  Dockerfile        Multi-stage build → distroless
  fly.toml          Fly.io deployment config

migrations/
  migrations/       SQL migration files (000001_initial.sql)
  Makefile           migrate-up, migrate-down, migrate-create

benchmark/          k6 load test scripts

.github/workflows/
  ci.yml            Lint + migration test on PR/push to main
  cd.yml            Deploy on release (migrations → Fly.io)
```

## Common Commands

```bash
# First-time setup
make install        # Downloads deps, installs tools, copies .env.example → .env

# Database
make db             # Starts PostgreSQL via docker-compose + runs migrations

# Run (with hot reload, swagger, dotenv)
make run            # Equivalent to: cd backend && make run

# Migrations
cd migrations
make migrate-up          # Apply all migrations
make migrate-down        # Roll back 1 migration
make migrate-create name=<name>  # Create new migration

# Linting
cd backend && golangci-lint run
```

## API Endpoints

- `GET  /api/health` — Health check
- `GET  /api/version` — App version
- `POST /api/v1/users` — Create user
- `GET  /api/v1/users` — List users
- `GET  /api/v1/users/:id` — Get user
- `DELETE /api/v1/users/:id` — Delete user

## Architecture & Conventions

- **Clean architecture:** handler → service → repository (interface) → postgres implementation
- **Dependency injection** via `Build()` function in `server/handler.go`
- **Sentinel errors** for domain errors (`ErrNotFound`, `ErrEmailTaken`) mapped to HTTP status in handlers
- **Build tags:** `swagger` and `dotenv` for conditional compilation
- **Validation:** go-playground/validator v10 with struct tags
- **Logging:** stdlib `log/slog`
- **Line length:** 120 characters max (enforced by golines)
- **Imports:** organized by goimports
- **Commit style:** conventional commits (`fix:`, `feat:`, `perf:`, `chore:`, `refactor:`)

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `DB_URL` | Yes | — | PostgreSQL connection string |
| `DEBUG` | No | `true` | Enable debug logging |
| `APP_PORT` | No | `8080` | Server port |
| `VERSION` | No | `v0.0.1` | App version |
| `ENVIRONMENT` | No | `local` | Environment name |
| `ALLOWED_ORIGINS` | No | `["*"]` | CORS allowed origins |

## Database

- PostgreSQL 18, connection via pgxpool
- UUID primary keys (VARCHAR(36))
- Migrations in `migrations/migrations/` (SQL format)

## CI/CD

- **CI:** golangci-lint + migration round-trip test (up/down) on PR/push to main
- **CD:** On release → build migration image, run migrations, deploy to Fly.io
- **No unit tests** — only k6 load tests in `benchmark/`

## Notes

- Frontend directory exists but is gitignored (not in repo)
- Gzip middleware is disabled (performance decision)
- Fly.io auto-scales to zero; 256MB memory, 1 CPU, London region
- Swagger UI available at `/swagger/*` when built with `swagger` tag
