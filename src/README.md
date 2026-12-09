# Week 3 — eShopOnContainers: Docker Compose & Docker Swarm

Orchestrates the 14 Week-2 microservices (pushed to Docker Hub under `talalnaveed/*:v1`)
plus their backing infrastructure (SQL Server, MongoDB, Redis, RabbitMQ, Seq, and two
Envoy API gateways).

## Prerequisites
- Docker Desktop running (WSL2 backend), ~8 GB RAM allocated
- The images referenced in `docker-compose.yml` are public on Docker Hub, so no build is required.

## Files
| File | Purpose |
|------|---------|
| `docker-compose.yml` | Base stack — services reference `talalnaveed/*:v1` images (no `build:` sections) |
| `docker-compose.override.yml` | Local ports + environment (auto-merged by `docker compose`) |
| `.env` | `ESHOP_EXTERNAL_DNS_NAME_OR_IP=localhost` and other defaults |
| `stack.rendered.yml` | Fully-resolved single file used for `docker stack deploy` (Part 2) |

---

## Part 1 — Docker Compose

From this `src/` directory:

```bash
docker compose up -d          # start everything (use --build only if you add build: sections)
docker compose ps             # check status
docker compose logs -f webmvc # follow a service's logs
```

Give the stack 1–2 minutes (SQL Server needs time to accept connections). Then browse:

| Component | URL |
|-----------|-----|
| Web Status (health dashboard) | http://localhost:5107/ |
| Web MVC | http://localhost:5100/ |
| Web SPA | http://localhost:5104/ |

Tear down:
```bash
docker compose down           # add -v to also remove the SQL/Mongo/Redis volumes
```

---

## Part 2 — Docker Swarm

Swarm can't use `build:`, so `docker-compose.yml` already uses **image references only** — good to go.

```bash
# 1. Enable Swarm on this node
docker swarm init

# 2. Render the merged Compose files into one resolved stack file
docker compose --env-file .env -f docker-compose.yml -f docker-compose.override.yml config > stack.rendered.yml

# 3. Validate it (fix any reported errors until clean)
docker stack config -c stack.rendered.yml

# 4. Deploy the stack
docker stack deploy -c stack.rendered.yml myapp

# 5. Check services
docker stack services myapp

# 6. Same URLs as Part 1 (5107 / 5100 / 5104)

# 7. Tear down
docker stack rm myapp
docker swarm leave --force
```

### Notes / gotchas
- The `version:` key is obsolete in current Compose and is ignored (harmless warning).
- Unset `ESHOP_*` / `INSTRUMENTATION_KEY` / `ORCHESTRATOR_TYPE` variables default to blank — expected for a local run.
- Swarm ignores `depends_on`; services start in parallel and retry until dependencies (e.g. SQL Server) are ready.
- On a single-node Swarm the published ports (5100/5104/5107) are reachable on `localhost` via the routing mesh.
