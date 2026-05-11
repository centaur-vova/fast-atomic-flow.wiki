> **Horse philosophy:** I'm not a fan of `docker compose` for local development. When PHP 8.4 and Go are already on my machine, I want full control. No magic. No "it works on my machine" — because it's *literally* my machine.

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| **PHP** | 8.4 (8.2 should work, but 8.4 is the horse's home) | + Composer |
| **Go** | 1.26.1 (older versions *probably* work, but no promises) | |
| **Node.js** | Any LTS | + npm |
| **Docker** | Any recent | Only for NATS, because running NATS natively is masochism |
| **Make** | Any | For the `make build` and `make run` commands |

## Step-by-step

### 1. Clone & prepare

```bash
git clone https://github.com/centaur-vova/fast-atomic-flow.git
cd fast-atomic-flow
cp .env.example .env
```

### 2. Create minimal `docker-compose.yaml` (NATS only)

Create this file in the project root:

```yaml
services:
  nutz:
    image: nats:latest
    container_name: atomic-flow-nats
    ports:
      - "4222:4222"
      - "8222:8222"
    command: -js
    restart: always
```

### 3. Fix `.env` for local development

Change these lines:

```diff
- API_URL=http://api:8081
+ API_URL=http://localhost:8081

- NATS_HOST=deez-nutz
+ NATS_HOST=127.0.0.1

- LOG_LEVEL=info
+ LOG_LEVEL=debug    # optional: see more logs while coding
```

**Optional tweaks** (open `.env` and go wild):

- `RATE_LIMITERS={}` — empty JSON = no rate limiting. Perfect for hammering your local box.
- `SERVER_WORKER_NUM=2` — match your CPU cores, or just vibe.
- `QUEUE_PREFETCH_BATCH=5` — bigger batches = more throughput, less control.
- `LOG_LEVEL=debug` — if you want to see *everything*.

### 4. Install dependencies

```
# Install Go dependencies (ws-proxy & api)
cd go
go mod tidy

# Install PHP dependencies
cd ..
composer install

# Install frontend dependencies
npm install

# Build frontend assets
make build
```

> 🐎 **What is `go mod tidy`?** It reads `go.mod`, downloads all required modules, and removes unused ones. Exactly what you need.

### 5. Run everything (three terminals, horse style)

**Terminal 1 — NATS:**
```
docker compose up
```
Wait for `Server is ready` message.

**Terminal 2 — Go WebSocket proxy:**
```
cd go
go run cmd/ws-proxy/main.go
```
You should see `msg="WebSocket Gateway ready" port=8080`.

**Terminal 3 — Go API (Semaphore):**
```
cd go
go run cmd/api/main.go
```
You should see `msg="API server started" port=8081`.

**Terminal 4 — PHP Swoole app:**
```
make run
# or directly: php bin/server.php
```
Expected output: `LISTEN : http://0.0.0.0:9501`

### 6. Open browser

Go to [http://localhost:9501](http://localhost:9501)

You should see the task board. If not — check that all four terminals are still running and have no red errors.

## Why this setup?

| What | Why |
|------|-----|
| NATS in Docker | Because installing NATS natively is pain. One `docker compose up` and you're done. |
| Go & PHP natively | Instant feedback. Change code → restart process. No rebuild, no `docker cp`, no waiting. |
| Four terminals | Each service logs independently. You see exactly what fails, when it fails. |
| `make run` | Wraps the Swoole start command. Because typing `php bin/server.php` is for ponies. |

## Troubleshooting

**Port already in use:**
- 4222 (NATS) → change `NATS_PORT` in `.env` and docker-compose.yaml
- 8080 (WS proxy) → change `WS_PORT` in `.env`
- 8081 (Go API) → change `API_PORT` and `API_URL` in `.env`
- 9501 (HTTP) → change `SERVER_PORT` in `.env`

**NATS connection refused:**
Wait 2–3 seconds after `docker compose up` before starting Go/ PHP. NATS needs a moment.

**Go modules not found:**
Run `go mod tidy` again. If still failing — delete `go.sum` and run `go mod download`.

**Makefile not found:**
You're either in the wrong directory or you don't have `make`. Install `make` or run `php bin/server.php` directly.

**"But bro, I don't have PHP 8.4":**
Use Docker for everything then. That's what the GHCR images are for. This workflow is for *horses*.

---

*Koni ne brosayut koney. Even at 4 AM. Especially at 4 AM.* 🐎💙