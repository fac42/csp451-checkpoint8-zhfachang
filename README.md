# UrbanEats — Docker Multi-Container Application

CSP-451 CheckPoint 8 — Docker Fundamentals and Containerisation

## Overview

UrbanEats is a local multi-container food-delivery application that runs with Docker Desktop. The stack now includes seven services on a custom bridge network named `urbaneats-net`:

- Web frontend on port 3000
- API backend on port 4000
- PostgreSQL database on port 5432
- Redis cache on port 6379
- RabbitMQ queue on port 5672 with the management UI on 15672
- Worker consumer for background notifications
- Nginx reverse proxy on port 80

The project uses multi-stage Node.js container builds, non-root application users, Docker secrets for sensitive credentials, and a persistent PostgreSQL volume.

## Architecture

```text
Browser → :80 → Nginx Proxy
                    ├── /     → Web :3000
                    └── /api/ → API :4000
                                   ├── PostgreSQL :5432
                                   ├── Redis :6379
                                   └── RabbitMQ :5672 → Worker
```

## Quick Start

```bash
# 1. Change into the project folder
cd csp451-checkpoint8-zhfachang

# 2. Create your environment file from the template
cp .env.example .env
# Edit .env and set your own values

# 3. Create the required Docker secret files
mkdir -p secrets
printf 'your_db_password' > secrets/db_password.txt
printf 'your_rabbitmq_user' > secrets/rabbitmq_default_user.txt
printf 'your_rabbitmq_password' > secrets/rabbitmq_default_pass.txt

# 4. Optional sanity check: start only the backing services first
docker compose up -d db cache queue
docker compose ps

# 5. Build and start the full stack
docker compose up -d --build
docker compose ps

# 6. Open the app
# Web app: http://localhost
# RabbitMQ UI: http://localhost:15672
```

## Project Structure

```text
csp451-checkpoint8-zhfachang/
├── api/                  # Orders REST API
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── web/                  # Frontend web app
│   ├── Dockerfile
│   ├── package.json
│   ├── server.js
│   └── public/
├── worker/               # RabbitMQ notification consumer
│   ├── Dockerfile
│   ├── package.json
│   └── worker.js
├── secrets/              # Docker secrets for database and RabbitMQ credentials
│   ├── db_password.txt
│   ├── rabbitmq_default_user.txt
│   └── rabbitmq_default_pass.txt
├── docker-compose.yml    # Full multi-container configuration
├── nginx.conf            # Reverse proxy rules
├── .env.example          # Environment variable template
├── .env                  # Local environment values (not committed)
└── README.md             # Project documentation
```

## Services

| Service | Image | Port(s) | Notes |
|---------|-------|---------|-------|
| web | urbaneats-web:1.0 | 3000 (internal) | Serves the frontend and health endpoint |
| api | urbaneats-api:1.0 | 4000 (internal) | Exposes order APIs and talks to PostgreSQL, Redis, and RabbitMQ |
| db | postgres:15-alpine | 5432 (internal) | Persistent data store with a named volume |
| cache | redis:7-alpine | 6379 (internal) | In-memory cache |
| queue | rabbitmq:3-management-alpine | 5672/15672 | Message broker with management UI |
| worker | urbaneats-worker:1.0 | none | Background notification consumer |
| proxy | nginx:alpine | 80 (host) | Routes traffic to web and api |

## Environment Variables

Copy `.env.example` to `.env` and set your own values:

```bash
DB_USER=postgres
DB_NAME=urbaneats
DB_PASSWORD=your_password
RABBITMQ_DEFAULT_USER=your_user
RABBITMQ_DEFAULT_PASS=your_password
```

## Required Secret Files

The compose stack also uses Docker secrets stored in the `secrets/` directory for PostgreSQL and RabbitMQ credentials. These files must exist before running `docker compose up`:

- `secrets/db_password.txt`
- `secrets/rabbitmq_default_user.txt`
- `secrets/rabbitmq_default_pass.txt`

These files are mounted into the relevant containers and should not be committed to source control.

## Security and Operational Notes

- All application containers run as the non-root user `app`.
- Sensitive credentials are supplied through Docker secrets and environment variables rather than being hardcoded.
- The API service is configured with `restart: unless-stopped`.
- The worker service has CPU and memory limits configured in Compose.
- The proxy exposes only port `80` and the RabbitMQ management UI exposes `15672` to the host.

## Useful Commands

```bash
# Show service status
docker compose ps

# View logs for the API service
docker compose logs -f api

# Stop all services
docker compose down

# Rebuild and restart the stack
docker compose up -d --build

# Health and API checks
curl http://localhost/health
curl http://localhost/api/health
curl -X POST http://localhost/api/orders \
  -H "Content-Type: application/json" \
  -d '{"item":"Pizza Margherita"}'
```
