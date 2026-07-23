# ======================================================================
# worker/Dockerfile — WRITE THIS FILE (Task 1.2)
# ======================================================================
# Requirements (see Assignment Brief, Task 1.2):
#   1. Multi-stage build: a 'builder' stage that installs production
#      dependencies (npm ci --omit=dev), then a lean runtime stage.
#   2. Base image: node:22-alpine (both stages).
#   3. Create and switch to a non-root user named 'app'
#      (hint: addgroup -S app && adduser -S app -G app).
#   4. HEALTHCHECK: pgrep -x node || exit 1
#      (this is a background worker with NO HTTP endpoint, so use a
#      process check; interval 30s, timeout 5s, start-period 20s,
#      retries 3).
#   5. Do NOT expose any port — this service only consumes from
#      RabbitMQ. Start it with: node worker.js
#
# Runtime files this service needs:
#   node_modules/ (COPY --from=builder) and worker.js (COPY it from the
#   build context — the builder stage only installs dependencies).
#
# Verify your work before moving on:
#   docker build -t urbaneats-worker:1.0 ./worker

FROM node:22-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY . .

FROM node:22-alpine AS runtime
WORKDIR /app

RUN apk add --no-cache procps \
    && addgroup -S app \
    && adduser -S app -G app

COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/worker.js ./worker.js
COPY --from=builder /app/package.json ./package.json

USER app
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 CMD pgrep -x node || exit 1
CMD ["node", "worker.js"]
