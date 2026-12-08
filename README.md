# Microshop — DevOps Implementation

A containerized microservices-based e-commerce application. This project demonstrates practical DevOps implementation using Docker, Docker Compose, Nginx as a web server and reverse proxy, PostgreSQL, and Redis.

The application code originates from the [Micro-service-project-route repository](https://github.com/mennakamel25/Micro-service-project-route). The DevOps work in this repository focuses on containerization, orchestration, networking, persistent storage, configuration management, reverse proxy integration, and troubleshooting.

## Architecture

```mermaid
flowchart TD
    B[Browser] -->|HTTP: localhost:80| N[Nginx]
    N -->|Static files| F[Frontend: HTML, CSS, JS]
    N -->|/api/*| G[API Gateway :8080]
    G --> U[User Service :3001]
    G --> P[Product Service :3002]
    G --> O[Order Service :3003]
    G --> T[Notification Service :3004]
    O -->|Reserve / release stock| P
    U --> D[(PostgreSQL)]
    P --> D
    O --> D
    T --> D
    G --> R[(Redis)]
    U --> R
    P --> R
    O --> R
    T --> R
```

Eight containers share the `microshop-net` Docker network. Nginx is the only service with a published host port (`127.0.0.1:80`). The frontend is served from a read-only bind mount, not a separate container. The gateway remains responsible for API routing, JWT verification, authorization and rate limiting. Backend services use internal service names for communication.

## Components

| Component | Responsibility | Internal port | Storage / Redis use |
|---|---|---:|---|
| Nginx | Static frontend and reverse proxy | 80 | Read-only frontend and configuration mounts |
| API Gateway | Routing, authentication, rate limiting and aggregated health | 8080 | Rate limiting and revoked-token checks |
| User Service | Registration, login, logout, profile and admin user list | 3001 | `users_db`; profile cache and token blacklist |
| Product Service | Catalogue, admin CRUD and stock reservation | 3002 | `products_db`; cache-aside and invalidation |
| Order Service | Create, list and cancel orders; stock reservation and compensation | 3003 | `orders_db`; order cache and idempotency keys |
| Notification Service | Consumes events and creates notifications | 3004 | `notifications_db`; Redis Streams and unread-count cache |
| PostgreSQL | Relational data storage | 5432 | `microshop-pgdata` volume |
| Redis | Caching, rate limiting, token revocation and event streams | 6379 | `microshop-redisdata` volume |

The original application defines the Redis stream events `user.registered`, `order.created`, `order.cancelled` and `product.created`.

## Technology stack

- JavaScript, Node.js and Express.js; vanilla HTML, CSS and JavaScript frontend.
- Docker and Docker Compose v2 for containerization and orchestration.
- Nginx (Alpine image) for static hosting and reverse proxying.
- PostgreSQL 16 and Redis 7 for persistence and caching.
- Git and GitHub for version control.

## DevOps implementation

- Containerized the five backend components (including the API gateway).
- Defined the application stack in `compose.yaml` with environment variables and dependency health checks.
- Reused a shared Docker network and named volumes for persistent data.
- Configured Nginx to serve the frontend and forward `/api/` requests to `gateway:8080` without removing the `/api/` prefix.
- Forwarded the observed client address and connection scheme using `X-Forwarded-For` and `X-Forwarded-Proto`.
- Removed the gateway's published port after validating reverse proxy access.
- Kept the real `.env` file out of Git and supplied an `.env.example` template.

## Project structure

```text
.
├── compose.yaml
├── .env.example
├── .gitignore
├── README.md
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── infra/
│   ├── nginx/default.conf
│   └── postgres/init.sql
├── services/
│   ├── gateway/
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   └── notification-service/
├── shared/lib/
├── scripts/
└── tests/
```

## Getting started

### Prerequisites

- Git, Docker Engine (or Docker Desktop) and Docker Compose v2.
- An available local TCP port 80.
- Access to this repository and the required container images.

### 1. Clone and configure

Clone this repository using its GitHub clone URL, then enter the project directory.

```bash
cp .env.example .env
```

Edit `.env` and replace all `CHANGE_ME` placeholders with strong, distinct values. Use a URL-safe PostgreSQL password if it is interpolated directly into database connection URLs. The internal token must be shared by the relevant services and the JWT secret must match between signing and verification components. Never commit `.env`.

### 2. Prepare external Docker resources

The deployment uses external resources. Create them if they do not already exist:

```bash
docker network inspect microshop-net >/dev/null 2>&1 || docker network create microshop-net
docker volume create microshop-pgdata
docker volume create microshop-redisdata
```

The PostgreSQL initialization script is mounted read-only and runs on first initialization of an empty data directory. It does not reinitialize an existing database volume. Changing the password in `.env` does not automatically change the password in an existing PostgreSQL database.

### 3. Prepare application images and start

```bash
docker compose config --quiet
docker compose build
```

The Compose file builds services with a `build` definition. For any service configured with only an `image` reference, its tagged image must already exist locally or be available in a registry. Inspect the current Compose definitions and service Dockerfiles before building those images manually. Expected application image tags in the training deployment are `gateway:v1`, `user-service:v1`, `product-service:v1`, `order-service:v1` and `notification-service:v1`.

```bash
docker compose up -d
docker compose ps
```

Open **http://localhost/** on the Docker host.

> The existing local deployment was verified. A clean installation on a second machine has not been validated; confirm image build contexts and external resources before distributing the setup.

### 4. Common operational commands

| Command | Purpose |
|---|---|
| `docker compose ps -a` | List containers and their states |
| `docker compose logs --tail=50 nginx` | Inspect Nginx logs |
| `docker compose logs --tail=50 gateway` | Inspect gateway logs |
| `docker compose exec nginx nginx -t` | Validate the running Nginx configuration |
| `docker compose stop` | Stop the stack without removing containers |
| `docker compose start` | Start existing containers |
| `docker compose down` | Remove Compose-managed containers; external resources are retained |

External volumes retain data across container recreation but are not backups. Do not delete them unless you intentionally want to discard their data.

## Reverse proxy and networking

Nginx configuration is stored in `infra/nginx/default.conf`. The frontend directory and configuration file are bind-mounted read-only inside the Nginx container.

```nginx
location / {
    try_files $uri $uri/ /index.html;
}

location /api/ {
    proxy_pass http://gateway:8080;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

The absence of a trailing slash on the `proxy_pass` URL preserves the API path expected by the gateway. The client address header is overwritten at the entry proxy rather than trusting a value supplied by the client.

The gateway and application services have no published host ports in the final local configuration. This limits direct access through host port mappings; it does not provide complete network segmentation between containers on the shared network. The stack uses HTTP for local development, not production TLS.

## Redis caching

The product service uses a cache-aside pattern:

1. Look for requested data in Redis.
2. On a cache miss, read PostgreSQL and populate Redis with a TTL.
3. On a cache hit, return the cached data.
4. Invalidate affected cache keys when product data changes.

The default product cache TTL is 60 seconds. Redis also supports rate limiting, token revocation and application event streams. The gateway's default rate limit is 300 requests per IP per minute.

## API reference

All public application API requests use the Nginx entry point (`http://localhost`). The routes below are retained from the original application documentation.

| Method | Path | Authorization |
|---|---|---|
| POST | `/api/users/register`, `/api/users/login` | Public |
| POST | `/api/users/logout` | User |
| GET/PATCH | `/api/users/me` | User |
| GET | `/api/users` | Admin |
| GET | `/api/products`, `/api/products/:id` | Public |
| POST/PATCH/DELETE | `/api/products[/:id]` | Admin |
| POST | `/api/orders` (optional `Idempotency-Key` header) | User |
| GET | `/api/orders`, `/api/orders/:id` | User (own) / admin |
| POST | `/api/orders/:id/cancel` | User (own) / admin |
| GET | `/api/notifications`, `/api/notifications/unread-count` | User |
| POST | `/api/notifications/:id/read`, `/api/notifications/read-all` | User |
| GET | `/api/health` | Public |

## Troubleshooting notes

| Symptom | Diagnosis / resolution |
|---|---|
| Host port 80 already occupied; Ubuntu Nginx returns 404 | A host-installed Nginx instance was listening on port 80. It was stopped and removed in this training environment. On other machines, identify the listener and choose an appropriate port or stop only an unneeded service. |
| `host not found in upstream "gateway"` | Nginx could not resolve the gateway name during startup. Recreating only the Nginx container restored service; the exact original DNS failure cause was not established. |
| Read-only configuration message during startup | Expected when the image entrypoint tries to modify the read-only mounted configuration. Check subsequent logs for actual errors. |
| Default Nginx welcome page | Check the browser cache and inspect the frontend bind mount and its `index.html`. Frontend access was subsequently confirmed by the trainee. |
| Gateway recreated with a different IP | Reload or restart Nginx if its upstream address is stale, after verifying gateway readiness. |

Useful diagnostic commands:

```bash
docker compose ps -a
docker compose logs --tail=50 nginx
docker network inspect microshop-net
sudo ss -ltnp 'sport = :80'
```

## Validation status

| Check | Status |
|---|---|
| Eight-container stack running | Observed in Compose output |
| Backend dependency health checks | Seven components reported healthy |
| `GET /api/products` via Nginx | Observed HTTP 200, JSON response, rate-limit headers and cache MISS |
| Frontend serving | Confirmed by trainee |
| Product cache HIT/MISS and TTL before Nginx integration | Completed in earlier training |
| Product cache invalidation before Nginx integration | Confirmed by trainee |
| Direct access through host port 8080 disabled; port 80 works | Confirmed by trainee |
| Additional end-to-end and UI suite execution | Deferred; not claimed as passed |
| Redis persistence across recreation and fresh-machine deployment | Not independently validated |

Optional smoke-check commands (not required to repeat for this training milestone):

```bash
curl -I http://localhost/
curl -i http://localhost/api/products
curl -i http://localhost/api/health
```

The original repository includes `tests/e2e.test.js` and `tests/ui.test.js`, plus `scripts/test.sh`. Its documented suite covers API integration, authentication, caching, orders, inventory, event-driven notifications, security and UI flows. The original test instructions may assume direct gateway or database/Redis access; review and adapt them for the current proxy-only port configuration before running. No additional test ports are exposed by default.

The original repository also provides `scripts/run-local.sh` for running without Docker and `scripts/sync-shared.sh` for synchronizing shared libraries. Those workflows were not revalidated as part of this deployment.

## Credits

- Original application: [mennakamel25/Micro-service-project-route](https://github.com/mennakamel25/Micro-service-project-route).
- DevOps implementation and practical training: Kasem.
- This repository documents a local development/training deployment, not a production-hardened release.
