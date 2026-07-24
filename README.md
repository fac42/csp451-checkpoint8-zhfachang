# UrbanEats — Docker Multi-Container Application (Starter)

CSP-451 CheckPoint 8 — Docker Fundamentals and Containerisation

## Overview

UrbanEats is a multi-container food-delivery platform that you will run
**locally with Docker Desktop** — no cloud account or Azure subscription is
needed for CK8. The finished stack is **7 containers** on a custom bridge
network (`urbaneats-net`).

**This is a PARTIAL starter.** The three application Dockerfiles
(`web/`, `api/`, `worker/`) and parts of `docker-compose.yml` are yours to
write — that is the graded work in Tasks 1.2 and 2.2. The application
source code (`server.js`, `worker.js`), `nginx.conf`, and the four
infrastructure service definitions are provided working — the only edit
they need is uncommenting the proxy's `depends_on` once your web and api
services exist (marked `TODO(proxy)` in `docker-compose.yml`).

## Target Architecture

```
Browser → :80 → Nginx Proxy
                    ├── /     → Web :3000  (Node.js + Express)
                    └── /api/ → API :4000  (Node.js + Express)
                                   ├── PostgreSQL :5432
                                   ├── Redis :6379
                                   └── RabbitMQ :5672 → Worker (consumer)
```

## Quick Start

```bash
# 1. Extract this starter package and enter the folder
cd CSP451_CK8_Student_Package

# 2. Create your .env file from the template
cp .env.example .env
# Edit .env and set your own passwords

# 3. Sanity check: bring up only the provided backing services
#    (nginx resolves its upstream hostnames at startup, so the proxy
#    cannot start until your web and api services exist — the proxy
#    joins the stack after Task 2.2)
docker compose up -d db cache queue
docker compose ps        # db, cache, queue running

# 4. Complete the TODOs (your graded work):
#      web/Dockerfile, api/Dockerfile, worker/Dockerfile   (Task 1.2)
#      docker-compose.yml web/api/worker service blocks    (Task 2.2)

# 5. Build and start the FULL stack
docker compose up -d --build
docker compose ps        # all seven services running

# 6. Access the application
# Web App:       http://localhost
# RabbitMQ UI:   http://localhost:15672
```

## Project Structure

```
CSP451_CK8_Student_Package/
├── web/                  # Customer-facing web application
│   ├── Dockerfile        # ← YOU write this (Task 1.2)
│   ├── server.js         # Express server (provided)
│   ├── public/           # Static HTML (provided)
│   ├── package.json
│   └── .dockerignore     # Provided — justify each line in Task 3.1
├── api/                  # Orders REST API
│   ├── Dockerfile        # ← YOU write this (Task 1.2)
│   ├── server.js         # Express + PostgreSQL/Redis/RabbitMQ (provided)
│   ├── package.json
│   └── .dockerignore
├── worker/               # Notification worker
│   ├── Dockerfile        # ← YOU write this (Task 1.2)
│   ├── worker.js         # RabbitMQ consumer (provided)
│   ├── package.json
│   └── .dockerignore
├── docker-compose.yml    # PARTIAL — complete web/api/worker (Task 2.2)
├── nginx.conf            # Reverse proxy configuration (provided)
├── .env.example          # Template environment variables
└── README.md             # This file
```

## Services

| Service | Image | Port | Description |
|---------|-------|------|-------------|
| web | urbaneats-web:1.0 (you build) | 3000 (internal) | Frontend serving HTML |
| api | urbaneats-api:1.0 (you build) | 4000 (internal) | REST API with PostgreSQL, Redis, RabbitMQ |
| db | postgres:15-alpine | 5432 (internal) | Persistent data store |
| cache | redis:7-alpine | 6379 (internal) | In-memory caching |
| queue | rabbitmq:3-management-alpine | 5672/15672 | Message queue |
| worker | urbaneats-worker:1.0 (you build) | None | Background notification consumer |
| proxy | nginx:alpine | **80 (exposed)** | Reverse proxy entry point |

## Security Notes

- All application containers must run as the non-root user `app`
  (a Task 1.2 requirement — verify with `docker exec <container> whoami`).
- Secrets live in `.env` (never hardcoded, never committed). Note that
  environment-variable secrets are still visible via `docker inspect` to
  anyone who can run Docker commands — you analyse this trade-off in
  Task 3.1.
- `.dockerignore` keeps `.git`, `node_modules`, and `.env` out of the
  build context.

## Environment Variables

Copy `.env.example` to `.env` and set your own values:

```bash
DB_PASSWORD=<your_password>
DB_USER=postgres
DB_NAME=urbaneats
RABBITMQ_DEFAULT_USER=<your_user>
RABBITMQ_DEFAULT_PASS=<your_password>
```

## Required Secret Files

The compose stack also requires secrets files inside `secrets/` for PostgreSQL and RabbitMQ. Create the following files with the matching values from your `.env` before running `docker compose up`:

- `secrets/db_password.txt`
- `secrets/rabbitmq_default_user.txt`
- `secrets/rabbitmq_default_pass.txt`

These files are mounted as Docker secrets and must exist for the containers in this project to build and start properly.

## Useful Commands

```bash
# View container status
docker compose ps

# View logs
docker compose logs -f api

# Stop all services
docker compose down

# Rebuild and restart
docker compose up -d --build

# Test API (once your web/api services are up behind the proxy)
curl -X POST http://localhost/api/orders \
  -H "Content-Type: application/json" \
  -d '{"item":"Pizza Margherita"}'
```
