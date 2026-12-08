# CloudPulse — Docker & Containerization (Module 04)

Containerized deployment of **CloudPulse** (a Flask + PostgreSQL service uptime and incident monitor) using **Docker** and **Docker Compose**. This module transitions the application from manual VM provisioning to a portable, reproducible multi-container stack: **Source Code → Dockerfile → Image → Container → Docker Compose → Running Application**.

---

## Architecture Overview

```text
[ Host Browser: localhost:8000 ]
               │
               ▼
┌────────────────────────────────────────────────────────┐
│  Docker Bridge Network: cloudpulse-net                 │
│                                                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │  Container: cloudpulse-web                       │  │
│  │  Image: python:3.12-slim (Non-Root: appuser)     │  │
│  │  Gunicorn WSGI Server (0.0.0.0:8000)             │  │
│  └───────────────────────┬──────────────────────────┘  │
│                          │  PostgreSQL (Port 5432)     │
│                          ▼                             │
│  ┌──────────────────────────────────────────────────┐  │
│  │  Container: cloudpulse-db                        │  │
│  │  Image: postgres:16-alpine (Healthcheck Enabled) │  │
│  └───────────────────────┬──────────────────────────┘  │
└──────────────────────────┼─────────────────────────────┘
                           │
                           ▼
             [ Named Volume: pgdata ]
         (Persistent Database Storage on Host)
```

### Tech Stack
* **Containerization & Orchestration:** Docker Engine, Docker Compose
* **Application Container:** Python `3.12-slim`, Flask, Flask-SQLAlchemy, Gunicorn, `psycopg[binary]`
* **Database Container:** `postgres:16-alpine` with named volume persistence

---

## Key Containerization & DevOps Implementations

1. **Dockerfile Optimization & Security:**
   * Built on `python:3.12-slim` to minimize image footprint.
   * Ordered `COPY requirements.txt` and `pip install` before copying source code to leverage Docker layer caching.
   * Created and switched to a non-root user (`appuser`) instead of running the WSGI server as `root`.
   * Added `.dockerignore` to exclude `.env`, `.git/`, `venv/`, `__pycache__/`, and screenshots from the build context.
2. **Multi-Container Orchestration (`docker-compose.yml`):**
   * Defined `web` and `db` services under a single Compose stack with `restart: unless-stopped`.
   * Configured a `pg_isready` healthcheck on `cloudpulse-db` paired with `depends_on: condition: service_healthy` so `cloudpulse-web` only boots after PostgreSQL is ready to accept connections.
3. **Isolated Networking & Persistent Volumes:**
   * Connected services over an isolated user-defined bridge network (`cloudpulse-net`), enabling internal DNS resolution via service name (`db:5432`) without exposing PostgreSQL ports to the host.
   * Mounted a named Docker volume (`pgdata`) to `/var/lib/postgresql/data` so uptime checks and incident records persist across container restarts and rebuilds.
4. **Environment & Secret Hygiene:**
   * Injected database credentials dynamically at runtime via `.env` (`env_file`) and committed `.env.example` as a safe configuration template.

---

## Quick Start (Run Locally)

### 1. Clone & Configure Environment
```bash
git clone [https://github.com/bryankyle113/codomax-cloud-devops-internship.git](https://github.com/bryankyle113/codomax-cloud-devops-internship.git)
cd codomax-cloud-devops-internship/module-04-docker-containerization

cp .env.example .env
# Edit .env with your desired local database password
```

### 2. Build & Start Containers
```bash
docker compose up --build -d
```

### 3. Verify Running Stack
```bash
docker ps
curl http://localhost:8000/health
```
Open `http://localhost:8000` in your browser to access the CloudPulse dashboard.

### 4. Clean Shutdown
```bash
# Stop containers while preserving database volume
docker compose down

# Stop containers and remove volumes
docker compose down -v
```

---

## Proof of Containerization

### Containers Running & Health Endpoint
![Docker Compose Up](screenshots/docker-compose-up.png)

### Persistent Volumes & Bridge Network
![Volumes and Network](screenshots/docker-volumes-network.png)

### Live Containerized Dashboard (`localhost:8000`)
![Live Dashboard](screenshots/dashboard-live.png)

### Database Connectivity Check (`/health`)
![Health Endpoint](screenshots/health-endpoint.png)
