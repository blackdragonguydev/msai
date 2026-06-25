# Capability: multi-tenant-platform

## ADDED Requirements

### Requirement: Tenant Identity

The platform SHALL model a tenant as exactly one small local business, identified by an internal UUID and a URL-safe `slug` used in admin URLs (e.g. `/admin/tenants/bluebird-cafe`).

A tenant row SHALL carry `display_name`, a `status` enum, `owner_user_id` (nullable, optional), `created_at`, `updated_at`, and `created_by_agent_id`.

#### Scenario: Create a tenant from an intake submission
- **WHEN** a customer submits the intake form with `business_name`, `industry`, and the remaining required fields
- **THEN** the platform creates a `tenants` row with `status = intake_received`, generates a unique `slug`, and writes the intake answers to `intake_responses`
- **AND** the tenant appears in the admin UI tenant list with status `intake_received`

#### Scenario: Tenant status lifecycle
- **WHEN** Stephen advances a tenant through onboarding
- **THEN** the platform SHALL allow transitions: `prospect` → `intake_received` → `configuring` → `active` → `paused` → `archived`
- **AND** SHALL reject any other transition with a 422 and a structured error

### Requirement: Multi-tenant Isolation

Every query that touches a domain table SHALL carry `tenant_id` and SHALL execute inside a request-scoped helper (`withTenant(tenantId, fn)`) that sets `tenant_id` for the duration of the handler. Direct table access from outside `withTenant` SHALL be a lint error.

#### Scenario: Endpoint enforces tenant scoping
- **WHEN** an authenticated admin issues `GET /v1/tenants/{slug}/conversations` for tenant A
- **THEN** the response SHALL contain only rows where `tenant_id = A.id`
- **AND** SHALL contain zero rows for any other tenant, even if `conversation_id` collides

#### Scenario: Filesystem isolation
- **WHEN** a knowledge file is uploaded for tenant A
- **THEN** the file SHALL be written under `/var/lib/hermes/tenants/{tenant_id}/knowledge/` with directory permissions `0700` owned by the `hermes` service user
- **AND** SHALL NOT be readable by any other tenant's service account

#### Scenario: Cross-tenant probe returns nothing
- **WHEN** an integration test issues requests for tenant A's resources while authenticated as tenant B
- **THEN** every response SHALL be `404 Not Found` (not `403 Forbidden`, so existence is not leaked)
- **AND** an audit-log entry SHALL record the cross-tenant attempt

### Requirement: Tenant Data Layout

The platform SHALL persist, scoped by `tenant_id`: tenant config (current + version history), knowledge file metadata + extracted chunks, integration credentials (encrypted), conversations + messages, audit events, and intake responses.

#### Scenario: Config versions are immutable
- **WHEN** Stephen saves a new persona edit
- **THEN** the platform SHALL insert a new `tenant_config_versions` row rather than mutating the prior version
- **AND** the prior version SHALL remain retrievable for rollback

#### Scenario: Integration credentials are encrypted at rest
- **WHEN** a tenant integration credential is saved
- **THEN** the platform SHALL encrypt the credential with AES-GCM using a key from a server-side environment variable
- **AND** SHALL persist only the ciphertext, IV, and auth tag
- **AND** SHALL never write the plaintext credential to logs, error reports, or audit entries

### Requirement: Per-tenant Config Schema

Per-tenant config SHALL be a JSON object validated against a versioned JSON Schema with shape `{ persona, tools, knowledge, integrations, channels }`. The schema SHALL carry an explicit `version` field (e.g. `"v0.1"`). Configs that fail validation SHALL be rejected with a structured error.

#### Scenario: Save validates against current schema
- **WHEN** the admin UI submits a tenant config
- **THEN** the platform SHALL validate it against the current schema version
- **AND** SHALL reject saves that fail validation, returning the path and reason for each invalid field

#### Scenario: Tool whitelist is fixed in v0
- **WHEN** an admin attempts to enable a tool not in the v0 whitelist
- **THEN** the platform SHALL reject the save with a clear "tool not available in v0" error
- **AND** SHALL NOT add the tool to the whitelist implicitly

#### Scenario: Hardcoded model and parameters
- **WHEN** any tenant's config is built
- **THEN** the platform SHALL use the same base model (`minimax/MiniMax-M3`), `temperature = 0.2`, and `max_tokens = 1024` for every tenant
- **AND** SHALL ignore any per-tenant override attempts (no such field exists in the v0 schema)

### Requirement: Onboarding Flow

The platform SHALL provide a 7-step onboarding flow: lead captured → intake form → consultation call → config drafting → test interaction → activation → pilot iteration. The customer-facing surface SHALL be limited to the intake form; everything from consultation onward SHALL be Stephen using the admin UI.

#### Scenario: Intake form captures the required fields
- **WHEN** a customer loads the intake form
- **THEN** the form SHALL collect: business name, industry, owner name + role, business hours (per weekday), address + service area, top-5 customer questions, channels today, desired integrations, tone preference, and hard guardrails
- **AND** SHALL persist the submission as an immutable `intake_responses` row

#### Scenario: Consultation review shows live config preview
- **WHEN** Stephen opens the consultation review for a tenant
- **THEN** the admin UI SHALL display intake answers on the left and a live-rendered config preview on the right
- **AND** SHALL allow Stephen to edit any field with structured controls
- **AND** SHALL allow Stephen to issue a test query and see the agent's real response

#### Scenario: Activation promotes a version
- **WHEN** Stephen clicks "Activate" on a saved config version
- **THEN** the platform SHALL set that version as the tenant's active config
- **AND** SHALL transition the tenant to `status = active`
- **AND** SHALL write an audit-log entry of type `activation` with `actor`, `config_version_id`, and timestamp

### Requirement: Hermes Integration Lifecycle

The platform SHALL invoke a tenant's Hermes agent on demand via Paperclip's `hermes_local` adapter, scoped to the tenant's active config. The platform SHALL NOT run persistent per-tenant agent workers or processes in v0.

#### Scenario: Inbound request triggers on-demand invocation
- **WHEN** an inbound channel (webchat in v0) delivers a customer message to `/v1/tenants/{slug}/interact`
- **THEN** the platform SHALL load the tenant's active `tenant_config_versions` row
- **AND** SHALL construct a `hermes_local` adapter invocation with persona, resolved tool list, knowledge index, model, and injected credentials
- **AND** SHALL stream the response back to the requesting channel
- **AND** SHALL persist the conversation and message rows

#### Scenario: Credentials are injected only at call time
- **WHEN** the adapter invocation runs
- **THEN** integration credentials SHALL be injected into the tool config at call time only
- **AND** SHALL NOT be persisted in the adapter's working memory beyond the request
- **AND** SHALL NOT be written to logs, error reports, or audit entries

#### Scenario: Paused tenant returns 423
- **WHEN** an inbound request arrives for a tenant with `status = paused`
- **THEN** the platform SHALL return HTTP `423 Locked` with a tenant-specific "we're temporarily unavailable" message
- **AND** SHALL NOT invoke the agent

#### Scenario: Archived tenant is hidden but retained
- **WHEN** a tenant is archived
- **THEN** the platform SHALL set `status = archived`, hide the tenant from active admin lists
- **AND** SHALL retain all config versions, conversations, and audit events for read-only inspection
- **AND** SHALL reject inbound requests with `410 Gone`

### Requirement: Audit Log

The platform SHALL write an append-only `tenant_audit_events` entry for every config save, activate, pause, archive, integration credential change, and Hermes invocation. Each entry SHALL include `actor`, `tenant_id`, `event_type`, optional `before`/`after` payloads, and timestamp. Audit entries SHALL be immutable.

#### Scenario: Config change is auditable
- **WHEN** any tenant config field changes
- **THEN** the platform SHALL write an audit entry with `event_type = config_save`
- **AND** SHALL include the changed fields and their before/after values
- **AND** SHALL include the actor (Stephen's user id or the agent id that saved the change)

#### Scenario: Invocation is auditable
- **WHEN** a Hermes invocation completes
- **THEN** the platform SHALL write an audit entry with `event_type = invocation`
- **AND** SHALL include `config_version_id`, `latency_ms`, and `outcome` (`success` / `error`)
- **AND** SHALL NOT include the customer message body, the agent response body, or any credential

### Requirement: Deployment Target

The platform SHALL be deployable on a single VPS using Docker Compose. The Compose file SHALL include the Node backend, Postgres 16, Nginx, and a Hermes knowledge index sidecar. The platform SHALL expose a single public HTTPS endpoint via Nginx with a Let's Encrypt certificate.

#### Scenario: Single-command deploy from main
- **WHEN** a commit lands on `main`
- **THEN** the GitHub Actions deploy job SHALL SSH to the VPS, run a pre-deploy `pg_dump`, then `docker compose pull && docker compose up -d`, then a `curl` health check
- **AND** SHALL roll back automatically if the health check fails (redeploy previous tag)

#### Scenario: Nightly backup to offsite storage
- **WHEN** the nightly cron fires
- **THEN** the platform SHALL run `pg_dump` and tar `/var/lib/hermes/tenants/` and sync the result to a Backblaze B2 bucket
- **AND** SHALL retain backups for 14 days

#### Scenario: Public surface is TLS-only
- **WHEN** any client connects to the platform
- **THEN** Nginx SHALL accept only TLS on port 443
- **AND** SHALL redirect plain HTTP on port 80 to HTTPS
- **AND** SHALL NOT expose Postgres (5432), the backend (8080), or any other internal port publicly

### Requirement: v0 Success Metric

The platform's v0 SHALL be considered successful when, and only when, one real small local business is onboarded end-to-end and runs ≥20 real customer interactions through their customized Hermes agent over a 2-week pilot, with zero cross-tenant data leaks and Stephen able to update the agent's config from the admin UI without engineer involvement.

#### Scenario: Pilot acceptance criteria
- **WHEN** the first pilot customer completes 2 weeks on the platform
- **THEN** the platform SHALL be considered v0-complete if all of the following are true:
  - At least 20 real customer interactions ran through the customer's Hermes agent.
  - Integration tests in `Requirement: Multi-tenant Isolation` pass with no failures.
  - A manual cross-tenant probe (test account from a second tenant) returns zero data from the pilot tenant.
  - Stephen updated the pilot tenant's config at least once during the pilot via the admin UI without paging the engineer.
- **AND** any failure SHALL open a follow-up change under `v1` rather than block v0 sign-off retroactively.