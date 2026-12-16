# Lahza — Clinic Appointments API

Multi-clinic appointment platform in Go. Each clinic gets its own isolated PostgreSQL schema, while patients, doctors, and staff sign in once with a global account and hold a separate role in every clinic they belong to.

A patient can book at any clinic on the platform; clinic staff manage doctors, schedules, availability, and appointment status inside their own clinic.

## At a glance

| | |
|---|---|
| **HTTP routes** | 29 routes across auth, clinics, patients, doctors, schedules, appointments, and health checks |
| **Database** | PostgreSQL 16 with 14 tables — 5 global tables and 9 clinical tables created inside every clinic schema |
| **Isolation** | One schema per clinic (`tenant_<slug>`); requests select a clinic with `X-Tenant-ID` and connections are pinned to its schema |
| **Booking safety** | PostgreSQL exclusion constraint blocks double-booking at the database level; `Idempotency-Key` makes booking retries return the original result |
| **Notifications** | NATS JetStream work queue with idempotent processing, bounded retries, and a dead-letter subject |
| **Tests** | 28 Go test functions across 7 test files, runnable with the race detector |

## Features

- **Multi-clinic tenancy** — every clinic's patients, doctors, schedules, appointments, notifications, and audit logs live in a dedicated schema. New clinics are provisioned programmatically by running the embedded clinical migrations into a fresh schema.
- **Global accounts, per-clinic roles** — one email/password account works across clinics. Roles (`admin`, `staff`, `doctor`, `patient`) are stored per clinic; login is tenant-free and the middleware resolves the caller's role for the requested clinic.
- **Patients** — global sign-up and login; each clinic automatically provisions a patient chart on first booking; staff can create, list, view, update, and delete patients in their clinic.
- **Doctors and schedules** — doctor profiles per clinic, recurring weekly schedules, date-specific schedule exceptions, and an availability endpoint that accounts for existing appointments.
- **Appointments** — booking, listing, detail view, and a guarded state machine:

  `scheduled → confirmed → completed`  
  `scheduled | confirmed → cancelled | no_show`

  Transitions are validated at the domain layer and enforced under concurrency.
- **Double-booking prevention** — a database exclusion constraint over active appointment time ranges rejects overlaps even under simultaneous requests. Only active statuses reserve time.
- **Idempotent booking** — clients can send an `Idempotency-Key`; replays return the stored response instead of creating a second appointment.
- **Async notifications** — appointment events publish to a NATS JetStream work queue. A durable consumer processes each message once, records delivery status in the clinic's `notifications` table, retries failures with tracking, and routes exhausted messages to a dead-letter subject.
- **Audit log** — appointment mutations write audit entries inside the clinic schema.
- **Operational hardening** — Redis-backed fixed-window rate limiting (default 60 requests/min per IP, fail-open if Redis is unavailable), security headers, request body limits, request IDs, trusted-proxy configuration, and structured logs.

## API overview

Base path: `/api/v1`. Clinical endpoints require both a Bearer token and `X-Tenant-ID: <clinic uuid>`.

| Area | Routes |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `GET /auth/me` |
| Clinics | `GET /tenants`, `GET /tenants/mine` |
| Patients | `POST /patients`, `GET /patients`, `GET /patients/:id`, `PATCH /patients/:id`, `DELETE /patients/:id` |
| Doctors | `GET /doctors`, `GET /doctors/:id`, `GET /doctors/:id/availability`, `POST /doctors`, `POST /doctors/:id/schedules`, `GET /doctors/:id/schedules`, `DELETE /doctors/schedules/:scheduleId`, `POST /doctors/:id/exceptions` |
| Appointments | `POST /appointments`, `GET /appointments`, `GET /appointments/:id`, `POST /appointments/:id/cancel`, `/reschedule`, `/confirm`, `/complete`, `/no-show` |
| Health | `GET /health`, `GET /ready` |

Patient and doctor management routes are restricted to clinic admins and staff. Appointment routes scope results to the caller (patients see their own; staff see the clinic's).

## How tenancy works

1. **Login is tenant-free.** The JWT identifies the user, not a clinic.
2. **Every clinical request names its clinic** with `X-Tenant-ID`. Middleware validates the clinic against the tenant registry, resolves the user's role from that clinic's `profiles` table (with a short-lived cache), and pins the database connection to that clinic's schema. No profile in a clinic grants patient-level access.
3. **Global tables** hold tenants, users, roles, user-role assignments, and tenant memberships. **Tenant tables** are created per clinic by embedded migrations.
4. **Legacy migration** — `cmd/migrate-to-tenants` moves an existing single-tenant database into a `default` clinic schema.

## Stack

| Layer | Technology |
|---|---|
| Language | Go 1.26 |
| HTTP | Gin |
| Database | PostgreSQL 16, pgx/v5, sqlc-generated queries |
| Migrations | golang-migrate with embedded tenant migrations |
| Auth | JWT HS256 (access 15m, refresh 168h), bcrypt cost 12 |
| Cache / limits | Redis 7 |
| Messaging | NATS JetStream |
| Observability | Prometheus metrics (`/metrics`): HTTP request latency, DB query latency, notification outcomes, queue depth; structured logs |
| Config | Environment variables via `caarlos0/env` |

## Quick start

```bash
git clone https://github.com/PandaX185/lahza.git
cd lahza

cp .env.example .env
# Set JWT_SECRET and JWT_REFRESH_SECRET (openssl rand -hex 32)

docker compose up -d        # PostgreSQL, Redis, NATS
make migrate-up
make run
```

The API listens on `:8080` by default. `make test-race`, `make vet`, and `make test-coverage` run the test suite, static checks, and coverage report.

## Project layout

```
cmd/
├── api/                    # Entry point and dependency wiring
└── migrate-to-tenants/     # Legacy single-tenant data migration
internal/
├── auth/                   # Register/login/refresh, JWT middleware
├── tenant/                 # Clinics, memberships, per-clinic profiles
├── patient/                # Clinic-scoped patient charts
├── doctor/                 # Doctors, schedules, exceptions, availability
├── appointment/            # Booking, idempotency, state machine, audit
├── notification/           # JetStream publisher, consumer, worker, store
├── server/                 # Router, tenant middleware, rate limit, security headers
└── platform/               # Config, DB pools, Redis, NATS, metrics
db/
├── migrations/global/      # Tenants and global identity tables
├── migrations/tenant/      # Clinical tables applied per clinic
└── queries/                # sqlc query sources
```

## License

MIT — see [LICENSE](LICENSE).

## Related

- [lahza-web](https://github.com/PandaX185/lahza-web) — bilingual Arabic/English Next.js web client foundation for Lahza.
