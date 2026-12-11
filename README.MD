# MedCareOS Clinical API

[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![.NET Continuous Integration](https://github.com/pabloordenes/medcare-cqrs-clinical-api/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/pabloordenes/medcare-cqrs-clinical-api/actions/workflows/ci.yml)

Event-driven clinical scheduling, no-show risk scoring, smart overbooking, and waiting-list backfill API built on .NET 10, PostgreSQL, EF Core, MediatR, and MassTransit/RabbitMQ.

---

## Problem & Scope

Outpatient clinics lose capacity to late cancellations and no-shows while reception teams manually chase confirmations and manage waiting lists.

- **In scope:** Clinical scheduling (appointments, doctors/staff, boxes, schedule blocks), patient confirmation lifecycles, no-show risk scoring & retry loops, deterministic waiting-list ranking & backfill offers, shadow/autonomous overbooking with collision resolution, human-in-the-loop (HITL) AI resolution approvals, reception tasks, and multi-channel notifications (Resend Email + Meta WhatsApp + signed webhooks).
- **Out of scope (externalized):** ML inference (`FastApiClinicalService` calls an external Python/FastAPI service) and multi-LLM anomaly resolution orchestration (delegated over RabbitMQ to **OMRO** via `Omro.Contracts`).

---

## Architecture Overview

```mermaid
flowchart LR
    Clients["Clinic / Patient Clients\n(Supabase JWT / Action Tokens)"] --> API["MedCareOS.Api\nASP.NET Core 10\nRateLimiter + RBAC"]
    OMRO["OMRO Orchestrator\n(OmroService RSA JWT)"] --> API
    Webhooks["Resend / Meta Webhooks\n(HMAC/Signature Verified)"] --> API

    API --> MediatR["MedCareOS.Application\nMediatR CQRS + Domain Services"]
    MediatR --> DB[("PostgreSQL (Npgsql)\nEF Core + Bus Outbox\n+ Message Inbox")]
    MediatR --> AI["External FastAPI\nClinical Scoring Service"]

    DB -- "EF Outbox / MassTransit" --> RMQ[["RabbitMQ\n(QuartzInMemory or\nDelayedExchange)"]]
    RMQ --> Consumers["MassTransit Consumers\n(ScoreAppointment, SendNotification,\nLateConfirmation, OverbookOpened,\nSlotReleased)"]
    RMQ -. "AnomalyDetected /\nResolutionApproved" .-> OMRO

    Workers["Hosted Background Services\n(NoShowDetection, ScoringRetry,\nScheduledActions, OfferExpiration,\nNotificationRetention)"] --> DB
    Consumers --> Channels["Resend Email /\nMeta WhatsApp\n(or Fake Dev Channels)"]
```

### Solution Structure

```text
MedCareOS.slnx
├── MedCareOS.Domain/                  # Entities, Enums, ValueObjects, Domain Services, Repository interfaces (0 NuGet deps)
├── MedCareOS.Application/             # MediatR CQRS handlers, Consumers, Workers, Ranking, Overbooking, Notifications
├── MedCareOS.Infrastructure/          # EF Core (Npgsql), Repositories, MassTransit/RabbitMQ, Inbox/Outbox, Notification channels
├── MedCareOS.Api/                     # Controllers, Security (JWT/Claims), IdempotencyKeyFilter, BackgroundServices, Program.cs
├── Omro.Contracts/                    # Shared MassTransit event & plan contracts for OMRO integration
├── MedCareOS.Application.UnitTests/   # 25 unit & Clean Architecture test suites (xUnit, Moq, FluentAssertions)
├── MedCareOS.Infrastructure.UnitTests/# 5 unit test suites (JWT tokens, FastAPI client, Resend/Meta channels, webhooks)
└── MedCareOS.IntegrationTests/        # 24 integration suites (WebApplicationFactory, MassTransit, Testcontainers.PostgreSql)
```

---

## Key Engineering Decisions & Trade-offs

| Area | Implementation | Why / Trade-off |
| --- | --- | --- |
| **Transactional Messaging & Idempotency** | MassTransit EF Core Outbox (`UsePostgres()`, `UseBusOutbox()`, 30-min duplicate window) + `EfMessageInboxStore` (`IMessageInboxStore`) + `IdempotencyKeyFilter` for HTTP mutations. | Guarantees atomic state + event publishing and protects consumers/endpoints against duplicate deliveries; adds outbox/inbox table writes and polling (`QueryDelay = 5s`). |
| **Dual Authentication & RBAC** | Supabase JWT (`JwtBearerDefaults`) enriched by `UserRoleClaimsTransformation` (`Administrador`, `Recepcionista`, `Medico`, `Paciente`) alongside a dedicated `OmroService` RSA-signed M2M JWT scheme (`role=omro_service`). | Isolates end-user identity from machine-to-machine orchestration calls; requires managing an RSA public/private PEM key pair for OMRO and external FastAPI signing (`AiTokenService`). |
| **Concurrency-Safe Scheduled Actions & Backfill** | Lease-based `ScheduledActionsWorker` (`ScheduledActionsProcessor`) and `WaitingListBackfillService`, verified with PostgreSQL `SKIP LOCKED` and concurrency tests (`ScheduledActionsPostgresSkipLockedTests`, `WaitingListBackfillConcurrencyTests`). | Prevents double-execution of reminders and double-booking of waiting-list slots under parallel workers; ties scheduling semantics closely to PostgreSQL locking behavior. |
| **Safe Overbooking Rollout** | Shadow decisions (`IOverbookShadowDecisionRepository`), autonomy readiness gating (`OverbookAutonomyEvaluator`, `TenantOverbookAutonomyController`), and collision override (`OverbookCollisionResolutionService`). | Lets clinics validate overbooking accuracy and audit policy changes before enabling autonomous overbooking; adds policy/audit tables and extra operational state. |
| **Notification Channels & Webhook Security** | Pluggable `INotificationChannel` (`ResendEmailNotificationChannel`, `MetaWhatsAppNotificationChannel`, plus `Fake*` dev channels), signature verification (`MetaWebhookSignatureVerifier`, `ResendWebhookSignatureVerifier`), and IP fixed-window rate limiting (`ProviderWebhooks`, `PublicPatientActions`). | Enables deterministic local/CI testing without external API calls while hardening public confirmation and webhook endpoints in production. |
| **Dead-Letter Observability & Redelivery** | `DeadLetterAlertObserver` hooked via `ConnectReceiveObserver`, `AdminQueuesController` (`/api/admin/queues/errors` & `/{queueName}/requeue`), and configurable `QuartzInMemory` or `RabbitMqDelayedExchange` redelivery. | Provides operational visibility and safe requeueing of faulted messages; `QuartzInMemory` keeps local setup lightweight at the cost of losing in-flight retry timers on restart. |

---

## API, Consumers & Workers Highlights

| Component | Entry Point / Class | Flow Summary |
| --- | --- | --- |
| **Appointments & Overbooking** | `AppointmentsController` (`api/appointments`), `AgendaController` (`api/agenda`) | Create appointments, check-in, state transitions, overbooking proposals, collision overrides, and doctor availability queries. |
| **Public Patient & Waiting-List Actions** | `PublicPatientActionsController` (`api/public/appointments`), `PublicWaitingListOffersController` (`api/public/waiting-list/offers`), `WaitingListController` (`api/waiting-list`) | Tokenized confirmation, decline, self-reschedule, and waiting-list offer accept/decline protected by `PublicPatientActions` rate limiting. |
| **HITL Resolutions & Reception Ops** | `ResolutionsController` (`api/resolutions`), `ReceptionTasksController` (`api/reception-tasks`), `TenantOverbookAutonomyController` (`api/admin/tenants/overbook-autonomy`) | Receive OMRO AI resolution proposals (`propose`), approve/reject pending plans, manage reception escalations, and audit overbooking autonomy readiness. |
| **Provider Webhooks & Queue Admin** | `NotificationWebhooksController` (`api/webhooks/notifications`), `AdminQueuesController` (`api/admin/queues`) | Signature-verified Meta WhatsApp and Resend Email callbacks; error-queue inspection and bounded requeueing. |
| **MassTransit Consumers** | `ScoreAppointmentConsumer`, `SendNotificationConsumer`, `LateConfirmationReceivedConsumer`, `OverbookOpenedConsumer`, `SlotReleasedConsumer` | Async no-show risk scoring, outbound notification dispatch, late-confirmation handling, and waiting-list backfill triggers. |
| **Background Workers** | `NoShowDetectionBackgroundService`, `ScoringRetryBackgroundService`, `ScheduledActionsWorker`, `WaitingListOfferExpirationWorker`, `NotificationRetentionBackgroundService` | Periodic no-show detection, exponential-backoff scoring retries, leased scheduled actions, offer expiry, and 30-day notification content retention cleanup. |

---

## Running Locally

### Prerequisites

- .NET 10 SDK
- PostgreSQL 15+ (local instance or Supabase)
- RabbitMQ 3+ (local instance or Docker container; default `localhost:5672`)
- Docker Desktop (required only for container builds and PostgreSQL Testcontainers integration tests)

### Required Configuration Keys

Configure secrets via `dotnet user-secrets` in `MedCareOS.Api` or environment variables (replace placeholders with your values):

```powershell
# Required at startup (Program.cs throws if missing)
dotnet user-secrets --project MedCareOS.Api set "ConnectionStrings:DefaultConnection" "Host=<DB_HOST>;Port=5432;Database=<DB_NAME>;Username=<DB_USER>;Password=<DB_PASSWORD>"
dotnet user-secrets --project MedCareOS.Api set "Supabase:ProjectId" "<YOUR_SUPABASE_PROJECT_ID>"

# External AI scoring service & RSA key (PEM content or file path)
dotnet user-secrets --project MedCareOS.Api set "AiService:BaseUrl" "http://localhost:8000/"
dotnet user-secrets --project MedCareOS.Api set "AiService:PrivateKeyContent" "<YOUR_RSA_PRIVATE_KEY_PEM>"

# Optional: RabbitMQ (defaults to localhost / guest / guest / QuartzInMemory)
# RabbitMq:Host, RabbitMq:Username, RabbitMq:Password, RabbitMq:VirtualHost, RabbitMq:RedeliveryMode

# Optional: OMRO M2M JWT verification (defaults to issuer=omro-orchestrator, audience=medcareos-api, role=omro_service)
# Omro:TenantId, OmroAuth:PublicKeyContent (or OmroAuth:PublicKeyPath)

# Optional: Live notification providers (appsettings.json defaults EmailProvider & WhatsAppProvider to "Fake")
# Notifications:EmailProvider, Notifications:WhatsAppProvider, Notifications:Resend:*, Notifications:WhatsApp:*
```

### Database Migrations & Run

```powershell
# Apply EF Core migrations to PostgreSQL
dotnet ef database update --project MedCareOS.Infrastructure --startup-project MedCareOS.Api

# Run API locally (Development)
dotnet run --project MedCareOS.Api
```

### Docker

```powershell
docker build -t medcareos-api .
docker run --rm -p 8080:8080 `
  -e ConnectionStrings__DefaultConnection="Host=<DB_HOST>;Port=5432;Database=<DB_NAME>;Username=<DB_USER>;Password=<DB_PASSWORD>" `
  -e Supabase__ProjectId="<YOUR_SUPABASE_PROJECT_ID>" `
  -e AiService__BaseUrl="http://<AI_SERVICE_HOST>/" `
  -e RabbitMq__Host="<RABBITMQ_HOST>" `
  medcareos-api
```

### Local URLs (`launchSettings.json` & `Program.cs`)

- **HTTP / HTTPS:** `http://localhost:5226` / `https://localhost:7044` (Container: `http://localhost:8080`)
- **OpenAPI JSON (Development only):** `http://localhost:5226/openapi/v1.json`
- **Health Check:** Not currently mapped in `Program.cs` (see Known Limitations).

---

## Testing & Known Limitations

### Running Tests

```powershell
dotnet test MedCareOS.slnx --configuration Release --verbosity normal
```

- **`MedCareOS.Application.UnitTests` (25 suites):** Appointment state machine, confirmation lifecycle, risk scoring & escalation policies, deterministic waiting-list ranker, overbooking autonomy/priority rules, notification state machine & template rendering, and `CleanArchitectureTests`.
- **`MedCareOS.Infrastructure.UnitTests` (5 suites):** `AiTokenService`, `FastApiClinicalService`, `ResendEmailNotificationChannel`, `MetaWhatsAppNotificationChannel`, and webhook signature verification.
- **`MedCareOS.IntegrationTests` (24 suites):** End-to-end API authorization (`SecurityAuthorizationTests`), MassTransit Outbox/consumers (`ScoreAppointmentOutboxAndConsumerTests`, `SendNotificationOutboxAndConsumerTests`), idempotency, HITL superseding, provider webhooks, waiting-list backfill concurrency, and PostgreSQL `SKIP LOCKED` worker tests via `Testcontainers.PostgreSql`.

### Known Limitations & Pending Improvements

1. **No `/health` endpoints mapped:** `MedCareOS.Api/Program.cs` does not yet register ASP.NET Core Health Checks (`/health/live`, `/health/ready`) for PostgreSQL or RabbitMQ readiness probes.
2. **OpenAPI JSON only (no interactive UI):** `MapOpenApi()` serves `/openapi/v1.json` in Development, without Swagger UI or Scalar mounted.
3. **In-memory redelivery by default & no local `docker-compose.yml`:** `RabbitMq:RedeliveryMode` defaults to `QuartzInMemory` (non-durable across restarts unless switched to `RabbitMqDelayedExchange`), and local Postgres/RabbitMQ dependencies are provisioned outside this repository.
