# Newtonite: Operations Under Pressure

[![CI](https://github.com/1himanshu1804442/newtonite-ops-2300971530064/actions/workflows/ci.yml/badge.svg)](https://github.com/1himanshu1804442/newtonite-ops-2300971530064/actions/workflows/ci.yml)

An internal operations management platform engineered for high-pressure teams to coordinate, triage, and resolve operational work reliably under concurrent usage, network retries, and role-based authorization rules.

Built for the **Newtonite Software Engineering Assessment** by **Roll No: `2300971530064`**.

---

## Architecture Overview

```mermaid
flowchart TD
    subgraph Client ["Frontend Layer (React 18 + Vite + TS)"]
        UI["Clean Dark UI"]
        Switcher["Role / Persona Switcher"]
        ConflictBanner["Concurrency Conflict Banner (409 Handler)"]
    end

    subgraph Server ["Backend Core (Spring Boot 3.2.5 + Java 17)"]
        Filter["IdempotencyFilter (Idempotency-Key)"]
        Controller["WorkItem, Team, User & Outbox Controllers"]
        Service["WorkItemService (State Machine & RBAC)"]
        Audit["ActivityAuditService (Append-Only)"]
        Worker["OutboxWorkerService (Scheduled Retry)"]
    end

    subgraph Storage ["Persistence Layer (PostgreSQL 16 / H2 dev)"]
        DB[("PostgreSQL 16")]
        T_Items[("work_items (@Version)")]
        T_Audit[("activity_events")]
        T_Idemp[("idempotency_records")]
        T_Outbox[("outbox_jobs")]
    end

    UI -->|REST + Idempotency-Key| Filter
    Filter --> Controller
    Controller --> Service
    Service --> T_Items
    Service -->|Same ACID Transaction| T_Audit
    Service -->|Same ACID Transaction| T_Outbox
    Worker -->|Poll & Retry| T_Outbox
```

---

## The 5 Non-CRUD Critical Behaviors

1. **Atomic Concurrent Claim:** Conditional SQL updates (`WHERE assignee_id IS NULL`) ensure only one operator wins an unassigned item; others receive HTTP `409 Conflict`.
2. **Optimistic Locking (Stale Edits):** JPA `@Version` fields block mutations with outdated `expectedVersion` values (`409 Conflict`).
3. **Idempotency Key Guard:** `IdempotencyFilter` caches responses for mutating requests carrying `Idempotency-Key` and replays them with `X-Cache-Lookup: HIT`.
4. **Role-Enforced Workflow State Machine:** Server-side transitions (`OPEN` → `IN_PROGRESS` → `AWAITING_APPROVAL` → `RESOLVED` → `CLOSED`). Approving (`AWAITING_APPROVAL` → `RESOLVED` / `RESOLVED` → `CLOSED`) requires **LEAD** or **ADMIN**; standard members receive `403 Forbidden`.
5. **Transactional Outbox Pattern:** Secondary events are saved to `outbox_jobs` in the same ACID transaction and drained asynchronously by `OutboxWorkerService`.

---

## Quickstart

### Docker Compose (PostgreSQL 16)
```bash
docker compose up --build
```
- **Frontend:** [http://localhost:3000](http://localhost:3000)
- **Backend API:** [http://localhost:8080](http://localhost:8080)
- **PostgreSQL:** `localhost:5432` (`newtonite_ops`, user `newtonite`, password `newtonite_password`)

> `docker-compose.yml` sets `SPRING_PROFILES_ACTIVE=postgres` so the backend uses PostgreSQL instead of the default `dev` H2 profile.

### Local Development (Without Docker)
1. **Backend** (defaults to `dev` profile using H2 in PostgreSQL compatibility mode; pass `SPRING_PROFILES_ACTIVE=postgres` to use PostgreSQL):
   ```bash
   cd backend
   mvn spring-boot:run
   ```
2. **Frontend:**
   ```bash
   cd frontend
   npm ci
   npm run dev
   ```

---

## Seeded Demo Personas

On first boot with an empty database, `DataSeeder` seeds **4 teams**, **12 users**, **12 memberships**, and **52 work items**:

| Name | Email | Team (`code`) | Role |
| :--- | :--- | :--- | :--- |
| **Alex Rivera** | `alex.rivera@newtonite.io` | Platform Engineering (`ENG-PLAT`) | **ADMIN** |
| **Elena Rostova** | `elena.rostova@newtonite.io` | Platform Engineering (`ENG-PLAT`) | **LEAD** |
| **Marcus Chen** | `marcus.chen@newtonite.io` | Platform Engineering (`ENG-PLAT`) | **MEMBER** |
| **Sarah Connor** | `sarah.connor@newtonite.io` | Site Reliability Engineering (`SRE-CORE`) | **ADMIN** |
| **Vikram Patel** | `vikram.patel@newtonite.io` | Site Reliability Engineering (`SRE-CORE`) | **LEAD** |
| **Chloe Martin** | `chloe.martin@newtonite.io` | Site Reliability Engineering (`SRE-CORE`) | **MEMBER** |
| **David Kim** | `david.kim@newtonite.io` | Security Operations (`SEC-OPS`) | **ADMIN** |
| **Priya Sharma** | `priya.sharma@newtonite.io` | Security Operations (`SEC-OPS`) | **LEAD** |
| **James Wilson** | `james.wilson@newtonite.io` | Security Operations (`SEC-OPS`) | **VIEWER** |
| **Aisha Diallo** | `aisha.diallo@newtonite.io` | Data Infrastructure (`DATA-INFRA`) | **ADMIN** |
| **Liam O'Connor** | `liam.oconnor@newtonite.io` | Data Infrastructure (`DATA-INFRA`) | **LEAD** |
| **Zoe Takahashi** | `zoe.takahashi@newtonite.io` | Data Infrastructure (`DATA-INFRA`) | **MEMBER** |

---

## Key API Endpoints

- `GET /api/work-items` — Filter, sort, and paginate work items.
- `GET /api/work-items/{id}` — Retrieve details (`X-User-Id` header or `actorId` query param).
- `POST /api/work-items` — Create a work item.
- `PATCH /api/work-items/{id}` — Update with `expectedVersion`.
- `POST /api/work-items/{id}/claim` — Atomic concurrent claim.
- `POST /api/work-items/{id}/assign` — Assign an operator.
- `POST /api/work-items/{id}/transition` — Role-enforced workflow transition.
- `GET /api/work-items/{id}/activities` — Append-only audit events.
- `GET /api/work-items/stats` — Dashboard metrics.

---

## Running Automated Tests

```bash
cd backend
mvn test
```

Runs 27 tests across 8 test classes (`ConcurrencyAndClaimTests`, `OptimisticLockingTests`, `IdempotencyTests`, `IdempotencyFilterIntegrationTest`, `WorkflowStateRulesTests`, `ResourceAuthorizationTests`, `TransactionalOutboxTests`, and `WorkItemWorkflowAndConcurrencyTest`).

---

## Engineering Decisions & Trade-offs

See [**`ENGINEERING_DECISIONS.md`**](ENGINEERING_DECISIONS.md) for architectural justifications and trade-offs.

---

## Known Limitations

1. **Simulated Authentication (No JWT/SSO):** Identity is passed via the UI Persona Switcher (`X-User-Id` header / actor request fields) rather than JWT or OAuth2 authentication.
2. **Outbox Polling Delay:** Jobs are processed by a scheduled polling worker rather than PostgreSQL `LISTEN/NOTIFY` or Kafka.
3. **Database Search:** Text filtering uses SQL matching rather than a dedicated search engine like OpenSearch.