# Helm Samples — Full Project Documentation

> **Branch:** `hk`  
> **Repo:** [https://github.com/Harishkiran/helm-samples](https://github.com/Harishkiran/helm-samples)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Services Deep Dive](#3-services-deep-dive)
   - [Company Service](#31-company-service)
   - [Person Service](#32-person-service)
   - [DB Migration](#33-db-migration)
   - [PostgreSQL](#34-postgresql)
4. [Helm Chart Structure](#4-helm-chart-structure)
5. [Key Changes Made to the Original Repo](#5-key-changes-made-to-the-original-repo)
6. [Running Locally with Docker (Without Kubernetes)](#6-running-locally-with-docker-without-kubernetes)
7. [API Reference](#7-api-reference)
8. [Clean Up](#8-clean-up)

---

## 1. Project Overview

This project is a **microservices deployment sample** using:

- **Node.js / Express** for two REST API services
- **PostgreSQL** as the shared relational database
- **Sequelize ORM** for database connectivity
- **Docker** for containerization
- **Helm** for Kubernetes deployment packaging
- **Traefik** as the Kubernetes ingress / reverse proxy

The project demonstrates real-world patterns:
- Helm chart templating with `values.yaml`
- Helm deployment hooks (post-install DB migration job)
- Docker networking between containers
- Persistent volumes for the database in Kubernetes
- Readiness and liveness probes for container health

---

## 2. Architecture

### Kubernetes (Helm) Deployment

```
[External Client]
       │
       ▼
[Traefik Ingress]
       ├── /api/company  →  [company Service (ClusterIP:80)]  →  [company Pod]
       └── /api/person   →  [person Service  (ClusterIP:80)]  →  [person Pod]
                                                                        │
                                                               [company-db Service]
                                                                        │
                                                               [PostgreSQL Pod]
                                                                        │
                                                         [PersistentVolumeClaim (20Gi)]

[Helm post-install hook]
       └── db-migration Job  →  runs schema.sql against PostgreSQL
```

### Local Docker Deployment

```
docker network: k8s-sample-net
       │
       ├── postgres (container)        → port 5432
       ├── company-service (container) → port 3009 → maps to container port 80
       └── person-service (container)  → port 3008 → maps to container port 80
```

All containers share the same Docker bridge network so they can reach each other by container name.

---

## 3. Services Deep Dive

### 3.1 Company Service

| Property | Value |
|---|---|
| Language | Node.js 18 (Express) |
| Internal Port | 80 (set via `COMPANY_PORT` env var) |
| External Port (Docker) | 3009 |
| Database | PostgreSQL via `DB_URL` env var |
| ORM | Sequelize v5 |
| Process Manager | pm2 (inside Docker) |

**Source Files:**

| File | Purpose |
|---|---|
| [`company-service/src/server.js`](helm-deployment/company-service/src/server.js) | Entry point — sets up Express, loads DB, registers routes |
| [`company-service/src/app/company.js`](helm-deployment/company-service/src/app/company.js) | Route handlers for all CRUD operations |
| [`company-service/src/models/index.js`](helm-deployment/company-service/src/models/index.js) | Initializes Sequelize connection using `DB_URL` |
| [`company-service/src/models/company.js`](helm-deployment/company-service/src/models/company.js) | Sequelize model definition for `company` table |
| [`company-service/Dockerfile`](helm-deployment/company-service/Dockerfile) | Docker image build instructions |

**Dockerfile highlights:**
- Base image: `node:18-alpine`
- Installs `pm2` globally as process manager
- Explicitly installs `pg@8` (PostgreSQL client for Node.js)
- Sets `COMPANY_PORT=80` as environment variable
- Starts server via `pm2-docker start src/server.js`

**Data Model:**

```sql
company (
  id          SERIAL PRIMARY KEY,
  name        VARCHAR(255) NOT NULL,
  description VARCHAR(255) NOT NULL
)
```

---

### 3.2 Person Service

| Property | Value |
|---|---|
| Language | Node.js 18 (Express) |
| Internal Port | 80 (set via `PERSON_PORT` env var, defaults to 3008) |
| External Port (Docker) | 3008 |
| Database | PostgreSQL via `DB_URL` env var |
| ORM | Sequelize v5 |
| Process Manager | pm2 (inside Docker) |

**Source Files:**

| File | Purpose |
|---|---|
| [`person-service/src/server.js`](helm-deployment/person-service/src/server.js) | Entry point — sets up Express, loads DB, registers routes |
| [`person-service/src/app/person.js`](helm-deployment/person-service/src/app/person.js) | Route handlers for all CRUD operations |
| [`person-service/src/models/index.js`](helm-deployment/person-service/src/models/index.js) | Initializes Sequelize connection |
| [`person-service/src/models/person.js`](helm-deployment/person-service/src/models/person.js) | Sequelize model definition for `person` table |
| [`person-service/Dockerfile`](helm-deployment/person-service/Dockerfile) | Docker image build instructions |

**Data Model:**

```sql
person (
  id         SERIAL PRIMARY KEY,
  first_name VARCHAR(255) NOT NULL,
  last_name  VARCHAR(255) NOT NULL
)
```

---

### 3.3 DB Migration

| Property | Value |
|---|---|
| Language | Node.js 18-alpine + `postgresql-client` (apk) |
| Purpose | Run `schema.sql` against PostgreSQL on deployment |
| In Kubernetes | Runs as a Helm `post-install` hook Job |
| In Docker | Run manually via `docker run` after postgres starts |

**Source Files:**

| File | Purpose |
|---|---|
| [`db-migrate/Dockerfile`](helm-deployment/db-migrate/Dockerfile) | Builds image with `psql` client + copies schema.sql |
| [`db-migrate/db/schema.sql`](helm-deployment/db-migrate/db/schema.sql) | Creates `company` and `person` tables using `CREATE TABLE IF NOT EXISTS` |

**Dockerfile:**
```dockerfile
FROM node:18-alpine
RUN apk add --no-cache postgresql-client
COPY ./db/schema.sql /db/schema.sql
CMD ["psql", "-f", "/db/schema.sql"]
```

The image packages `psql` (the PostgreSQL CLI client) and the schema file. The actual command to run migration passes connection arguments at runtime:

```bash
docker run --rm --network k8s-sample-net \
  -e PGPASSWORD=postgres \
  k8s-db-migrate \
  psql -h postgres -U postgres -d k8s-sample -f /db/schema.sql
```

---

### 3.4 PostgreSQL

| Property | Value |
|---|---|
| Image | `postgres` (latest, for Docker) / `postgres:11.1-alpine` (Helm chart) |
| Database | `k8s-sample` |
| User | `postgres` |
| Password | `postgres` |
| Port | 5432 |

In Kubernetes, PostgreSQL is deployed with:
- A **Deployment** ([`db-deployment.yaml`](helm-deployment/company/templates/db-deployment.yaml)) using `strategy: Recreate` to safely handle PVC remounts
- A **Service** ([`db-svc.yaml`](helm-deployment/company/templates/db-svc.yaml)) named `company-db` for internal DNS
- A **PersistentVolumeClaim** ([`db-pvc.yaml`](helm-deployment/company/templates/db-pvc.yaml)) of 20Gi for data persistence

---

## 4. Helm Chart Structure

```
helm-deployment/company/
├── Chart.yaml                    ← Chart metadata (name, version)
├── values.yaml                   ← All configurable values
├── _include.yaml                 ← Shared include definitions
└── templates/
    ├── _helpers.tpl              ← Template helper functions
    ├── company-deployment.yaml   ← Deployment for company-service
    ├── company-svc.yaml          ← ClusterIP Service for company-service
    ├── person-deployment.yaml    ← Deployment for person-service
    ├── person-svc.yaml           ← ClusterIP Service for person-service
    ├── db-deployment.yaml        ← Deployment for PostgreSQL
    ├── db-svc.yaml               ← ClusterIP Service for PostgreSQL
    ├── db-pvc.yaml               ← PersistentVolumeClaim for PostgreSQL
    ├── db-migration-job.yml      ← Helm hook Job to run schema migration
    └── ingress.yaml              ← Traefik Ingress routing rules
```

### values.yaml Summary

```yaml
database:
  host: company-db          # K8s service name for postgres
  name: k8s-sample
  user: postgres
  password: postgres
  persistence:
    size: 20Gi

company:
  port: '3009'
  image:
    repository: harishkiran/k8s-company-service
    tag: 1.0.9

person:
  port: '3008'
  image:
    repository: harishkiran/k8s-person-service
    tag: 1.0.9

dbMigration:
  image:
    repository: harishkiran/k8s-db-migration
    tag: 1.0.9

hostname: localhost
```

### Helm Hook — DB Migration Job

The [`db-migration-job.yml`](helm-deployment/company/templates/db-migration-job.yml) uses Helm lifecycle hooks:

```yaml
annotations:
  "helm.sh/hook": post-install
  "helm.sh/hook-weight": "-5"
  "helm.sh/hook-delete-policy": hook-succeeded
```

- **`post-install`** — runs after all other resources are deployed
- **`hook-weight: -5`** — controls ordering among multiple hooks (lower = earlier)
- **`hook-delete-policy: hook-succeeded`** — auto-deletes the Job pod after success

The Job also has an **init container** that waits for PostgreSQL to be ready before running the migration:

```yaml
initContainers:
  - name: wait-for-db
    image: postgres:16-alpine
    command:
      - sh
      - -c
      - until pg_isready -h <db-host> -U <user>; do sleep 3; done
```

### Ingress Routing (Traefik)

```
hostname: localhost
  /api/company  →  Service: company  (port 80)
  /api/person   →  Service: person   (port 80)
```

### Health Probes (Company & Person Deployments)

```yaml
readinessProbe:
  tcpSocket:
    port: http
  initialDelaySeconds: 30
  periodSeconds: 20

livenessProbe:
  httpGet:
    path: /api/company   # or /api/person
    port: http
  initialDelaySeconds: 45
  periodSeconds: 20
```

---

## 5. Key Changes Made to the Original Repo

The following changes were made on branch `hk` from the original repository:

### ✅ Dockerfiles — Updated Base Image
**All three Dockerfiles** were updated to use `node:18-alpine` instead of the original older Node.js version, ensuring compatibility with modern npm packages and security patches.

### ✅ `pg` Driver — Explicit Install in Dockerfiles
Both `company-service` and `person-service` Dockerfiles explicitly install `pg@8`:
```dockerfile
RUN npm install pg@8
```
This was required because Sequelize v5 does not automatically pull the correct PostgreSQL driver version, causing connection failures at runtime.

### ✅ DB Migration Dockerfile — Replaced Node Migration with `psql`
The original `db-migrate` service used Sequelize CLI migrations (`sequelize db:migrate`). This was replaced with a simpler, more reliable approach:
- The Dockerfile installs `postgresql-client` via `apk`
- Migration is done by running `psql` directly with `schema.sql`
- Eliminates dependency on Sequelize migration state tracking for initial schema setup

### ✅ `schema.sql` — Used `CREATE TABLE IF NOT EXISTS`
```sql
CREATE TABLE IF NOT EXISTS company ( ... );
CREATE TABLE IF NOT EXISTS person  ( ... );
```
This makes the migration **idempotent** — safe to re-run without errors if tables already exist.

### ✅ Helm `db-migration-job.yml` — Added Init Container
An `initContainer` using `pg_isready` was added to the migration Job to **wait for PostgreSQL** to accept connections before attempting the schema migration. Without this, the Job would fail on a race condition when the DB pod hadn't fully started yet.

### ✅ Helm `db-migration-job.yml` — Updated Migration Command
Changed the container command to directly invoke `psql` with the schema file:
```yaml
command: ["psql", "-h", "<host>", "-U", "<user>", "-d", "<db>", "-f", "/db/schema.sql"]
```

### ✅ Company Deployment — `COMPANY_PORT` Hardcoded to `"80"`
In [`company-deployment.yaml`](helm-deployment/company/templates/company-deployment.yaml), the environment variable is explicitly set:
```yaml
- name: COMPANY_PORT
  value: "80"
```
This ensures the Express server always listens on port 80 inside the container, matching the Service's `targetPort`.

---

## 6. Running Locally with Docker (Without Kubernetes)

This is the easiest way to run and test the project end-to-end without needing a Kubernetes cluster or Helm.

### Prerequisites
- Docker installed and running

### Step 1 — Clone the Repo

```bash
git clone https://github.com/Harishkiran/helm-samples.git
cd helm-samples
git checkout hk
```

### Step 2 — Create Docker Network

```bash
docker network create k8s-sample-net
```

All containers must be on the same network to communicate by name.

### Step 3 — Run PostgreSQL

```bash
docker run -d --name postgres --network k8s-sample-net \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=k8s-sample \
  -p 5432:5432 postgres
```

### Step 4 — Run DB Migration

```bash
sleep 5   # wait for postgres to be ready

cd helm-deployment/db-migrate
docker build -t k8s-db-migrate .

docker run --rm --network k8s-sample-net \
  -e PGPASSWORD=postgres \
  k8s-db-migrate \
  psql -h postgres -U postgres -d k8s-sample -f /db/schema.sql
```

> This builds the migration image and runs `schema.sql` directly against the postgres container.

### Step 5 — Run Company Service

```bash
cd helm-deployment/company-service
docker build -t k8s-company-service .

docker run -d --name company-service --network k8s-sample-net \
  -e DB_URL=postgres://postgres:postgres@postgres:5432/k8s-sample \
  -p 3009:80 k8s-company-service
```

### Step 6 — Run Person Service

```bash
cd helm-deployment/person-service
docker build -t k8s-person-service .

docker run -d --name person-service --network k8s-sample-net \
  -e DB_URL=postgres://postgres:postgres@postgres:5432/k8s-sample \
  -p 3008:80 k8s-person-service
```

### Step 7 — Verify

```bash
curl http://localhost:3009/api/company; echo
curl http://localhost:3008/api/person; echo
```

**Expected:** `[]` from both ✅ (empty arrays = tables exist, no data yet)

---

## 7. API Reference

> **Note:** Replace `/1` in PUT/DELETE with the actual `id` from a GET or POST response.

### Company Service — `http://localhost:3009`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/company` | List all companies |
| GET | `/api/company/:id` | Get company by ID |
| POST | `/api/company` | Create a company |
| PUT | `/api/company/:id` | Update a company |
| DELETE | `/api/company/:id` | Delete a company |

**POST — Create Company**
```bash
curl -X POST http://localhost:3009/api/company \
  -H "Content-Type: application/json" \
  -d '{"name": "Acme Corp", "description": "A test company"}'
```

**PUT — Update Company**
```bash
curl -X PUT http://localhost:3009/api/company/1 \
  -H "Content-Type: application/json" \
  -d '{"name": "Acme Corp Updated", "description": "Updated description"}'
```

**DELETE — Delete Company**
```bash
curl -X DELETE http://localhost:3009/api/company/1; echo
```

---

### Person Service — `http://localhost:3008`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/person` | List all persons |
| GET | `/api/person/:id` | Get person by ID |
| POST | `/api/person` | Create a person |
| PUT | `/api/person/:id` | Update a person |
| DELETE | `/api/person/:id` | Delete a person |

**POST — Create Person**
```bash
curl -X POST http://localhost:3008/api/person \
  -H "Content-Type: application/json" \
  -d '{"first_name": "John", "last_name": "Doe"}'
```

**PUT — Update Person**
```bash
curl -X PUT http://localhost:3008/api/person/1 \
  -H "Content-Type: application/json" \
  -d '{"first_name": "Jane", "last_name": "Doe"}'
```

**DELETE — Delete Person**
```bash
curl -X DELETE http://localhost:3008/api/person/1; echo
```

---

## 8. Clean Up

```bash
# Stop and remove containers
docker rm -f company-service person-service postgres

# Remove images
docker rmi k8s-company-service k8s-person-service k8s-db-migrate

# Remove network
docker network rm k8s-sample-net
```
