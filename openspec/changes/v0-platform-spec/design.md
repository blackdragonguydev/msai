# Design — v0 Multi-tenant Hermes-agent Platform

## Context

- Company goal: **Helping neighbors level up with technology.**
- First product: a multi-tenant platform that hosts one customized Hermes agent per small local business.
- Today: only the CEO agent exists. Founding Engineer agent exists but has no product code yet. No infra, no repos, no customers.
- Customer is a small local business — one business = one tenant = one Hermes agent. No multi-agent fan-out in v0.
- Operator of the platform is **Stephen (human CTO/CAIO)**, who consults with each customer, shapes their agent, and activates it from an admin UI. End customers do not log in to anything in v0.
- Platform integrates with Paperclip's existing `hermes_local` adapter; we do not fork Hermes in v0.
- v0 success = one real small-business customer onboarded end-to-end, running real interactions through their customized agent.

## Goals / Non-Goals

**Goals:**

- Ship the thinnest end-to-end vertical slice that proves the multi-tenant model works.
- Keep the surface area small enough that one engineer can ship it within the first quarter.
- Make every per-tenant config change auditable and reversible.
- Make multi-tenant isolation a first-class concern from day one — even at one tenant, the patterns must support N tenants without rework.
- Make the consultation flow operable by Stephen alone, without engineer involvement.

**Non-Goals:**

- Customer-facing login, dashboard, billing, or self-service.
- Per-tenant model selection, fine-tuning, or persistent memory across requests beyond in-context model memory.
- High availability, multi-region, zero-downtime deploys.
- Multi-agent orchestration per business.
- Production-grade observability (we ship stdout + a health endpoint; real Sentry / Datadog is v1).
- Hard-delete / GDPR purge tooling (we archive only in v0).

## Decisions

### 1. Single Postgres, row-level `tenant_id` scoping (not schema-per-tenant)

- One database, one schema, every domain table carries `tenant_id`.
- A `withTenant(tenantId, fn)` helper is the only allowed way to access tenant data; direct table access without it is a lint error.
- Trade-off: schema-per-tenant gives stronger blast-radius isolation but adds migration overhead, connection-pool pressure, and operational complexity for no security gain at v0 scale (≤5 tenants).

### 2. Invoke-on-demand via `hermes_local`, no persistent per-tenant workers

- Each inbound customer interaction triggers a fresh `hermes_local` adapter invocation scoped to the tenant's active config version.
- The platform loads config, builds the adapter payload, invokes, streams response back to the channel, persists messages, returns to idle.
- No long-running agent process per tenant. No state to restart, no memory leaks to debug, no per-tenant process isolation to design.
- Trade-off: per-request cold-start cost. For our target customers (low request volume, SMB chat hours), cold-start is acceptable; persistent workers are a v1 problem if load justifies it.

### 3. Versioned JSON config (not free-form YAML)

- Per-tenant config is a JSON object validated against a JSON Schema with a `version` field (e.g. `"v0.1"`).
- Every save creates a new immutable `tenant_config_versions` row. Activation promotes a version. We can roll back.
- Trade-off: schema migration is explicit code rather than free-form. That is the point — we want explicit, reviewable, reversible changes.

### 4. Single VPS + Docker Compose (not Kubernetes)

- One VPS, Docker Compose for the backend + Postgres + Nginx + Hermes index sidecar.
- Files mounted to `/var/lib/hermes/tenants/{tenant_id}/` with directory permissions `0700`.
- Nightly `pg_dump` + tar of knowledge files retained 14 days on the VPS, offsite sync to a Backblaze B2 bucket.
- CI on every PR (lint, typecheck, unit, integration against throwaway Postgres); deploy on merge to `main` via GitHub Actions SSH + `docker compose pull && up -d` + health check. Rollback = redeploy previous tag.
- No staging environment in v0 — we add a staging-prod split in v1 once we have >1 tenant.
- Trade-off: no zero-downtime deploys. Acceptable for v0 because we have no paying customers yet; v1 once we do.

### 5. Consultation flow lives inside the same admin UI as the platform

- The customer-facing surface is just the intake form (one page, ~10 fields).
- Everything from "consultation review" onward is Stephen using the admin UI: intake answers on the left, live config preview on the right, test-query box, save/activate buttons.
- Trade-off: one UI to build and maintain. Customer-facing portal deferred to v1.

### 6. Hardcoded model and parameters in v0

- All tenants share the same base model (`minimax/MiniMax-M3`) and the same temperature, max-tokens, etc., in v0.
- Per-tenant model choice, temperature tuning, and token-limit tuning are explicitly deferred.
- Trade-off: less tenant flexibility. Acceptable because per-tenant tuning is unproven territory and we want to learn what tenants actually need before we engineer for it.

## Risks / Trade-offs

| Risk | Likelihood | Impact | Mitigation |
| ---- | ---------- | ------ | ---------- |
| Cross-tenant data leak via forgotten `tenant_id` filter | Low (lint catches it) | Critical | `withTenant` helper + lint rule + integration tests that assert tenant scoping on every endpoint. |
| Cold-start latency makes a tenant feel slow | Medium | Medium | Stream the response; benchmark early in the pilot; revisit if persistent workers are justified. |
| Single-VPS outage takes pilot offline | Low | Medium (no paying customers yet) | Offsite backup + documented redeploy runbook; v1 adds HA once we have revenue. |
| Stephen spends too much time hand-authoring system prompts | Medium | Medium | v0 accepts this as a cost; v1 can add an "intake-to-persona-draft" pass. |
| Scope creep into customer dashboard / billing before v0 ships | High | High | Out-of-scope list in proposal.md is the contract; new requests get filed against v1 or a follow-up change. |
| `hermes_local` adapter changes underneath us | Low | Medium | Pin adapter version; integration tests cover adapter contract; we ship behind the Paperclip `hermes_local` API surface, not its internals. |
| Pilot customer churns because v0 is too thin | Medium | Low (one customer) | Pilot acceptance criterion is learning, not retention. Iterate. |
| OpenSpec repo lives under the wrong GitHub owner (`blackdragonguydev/msai` vs the requested `stephenthedev/msai`) | Resolved | Low | Repo did not exist on `stephenthedev`; PR is staged on a fork and re-targeting is one-line work once Stephen creates the canonical repo or grants collaborator access. |