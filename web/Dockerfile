# ======================================================================
# web/Dockerfile — WRITE THIS FILE (Task 1.2)
# ======================================================================
# Requirements (see Assignment Brief, Task 1.2):
#   1. Multi-stage build: a 'builder' stage that installs production
#      dependencies (npm ci --omit=dev) and runs `npm run build`,
#      then a lean runtime stage that copies only what it needs.
#   2. Base image: node:22-alpine (both stages).
#   3. Create and switch to a non-root user named 'app'
#      (hint: addgroup -S app && adduser -S app -G app).
#   4. HEALTHCHECK: wget -qO- http://127.0.0.1:3000/health || exit 1
#      (use 127.0.0.1, not localhost: alpine resolves localhost to ::1
#      first, while the provided server.js listens on IPv4 0.0.0.0 only)
#      (interval 30s, timeout 5s, start-period 10s, retries 3).
#   5. EXPOSE 3000 and start the service with: node server.js
#
# Runtime files this service needs from the builder stage:
#   node_modules/, server.js, public/
#
# Verify your work before moving on:
#   docker build -t urbaneats-web:1.0 ./web

FROM node:22-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY . .
RUN npm run build

FROM node:22-alpine AS runtime
WORKDIR /app

RUN apk add --no-cache wget \
    && addgroup -S app \
    && adduser -S app -G app

COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/server.js ./server.js
COPY --from=builder /app/public ./public
COPY --from=builder /app/package.json ./package.json

USER app
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 CMD wget -qO- http://127.0.0.1:3000/health || exit 1
CMD ["node", "server.js"]
