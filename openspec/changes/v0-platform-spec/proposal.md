# Proposal: v0 Multi-tenant Hermes-agent Platform

## Why

The company's mission is **helping neighbors level up with technology**, and the first product is a multi-tenant Hermes-agent platform that lets a small local business (shop, cafe, trade, local service) get a customized AI agent that handles its day-to-day customer interactions.

Without a written v0 contract, the founding engineer has no fixed shape to build against, the human CTO/CAIO has no artifact to sign off on, and we will scope-creep into Kubernetes, customer dashboards, and per-tenant model selection before we have a single paying pilot. This change freezes the v0 shape so we can ship one end-to-end vertical slice and learn from a real customer before designing v1.

## What Changes

- Define a tenant model where **one tenant = one small local business = one customized Hermes agent**.
- Define a per-tenant config schema (versioned JSON) covering persona, tools, knowledge, integrations, and channels.
- Define a Stephen-facing onboarding and consultation flow that runs entirely inside a single admin UI.
- Define how the platform integrates with Paperclip's `hermes_local` adapter: **invoke-on-demand per request**, not persistent per-tenant workers.
- Define a deployment target: **single VPS + Docker Compose + Postgres + Nginx**, with GitHub Actions CI/CD.
- Define the **single v0 success metric**: one real small local business onboarded end-to-end, running ≥20 real interactions over a 2-week pilot, zero cross-tenant data leaks, and Stephen able to update the agent's config without engineer involvement.

## Capabilities

### New Capabilities

- `multi-tenant-platform`: Tenant identity, per-tenant data layout, multi-tenant isolation controls, lifecycle states, audit log, and the single-VPS deployment target that hosts one customized Hermes agent per small local business.
- `tenant-onboarding`: The end-to-end flow from lead capture through intake form, Stephen's consultation review UI, draft-config generation, test interaction, and one-click activation.
- `tenant-config`: The versioned JSON config schema that drives a tenant's Hermes agent — persona, tools, knowledge, integrations, channels — plus the rule that credentials are injected only at call time.
- `hermes-integration`: The per-request lifecycle for invoking Paperclip's `hermes_local` adapter against a tenant's active config, including spin-up, invocation, credential handling, audit logging, and pause/archive teardown semantics.

### Modified Capabilities

None. This is the first change in a new project; there are no existing specs to modify.

## Impact

**New code / new systems (all v0):**

- Node 22 + TypeScript backend, single Docker container, listens on `:8080`.
- Postgres 16 container, row-level `tenant_id` scoping on every table.
- Nginx container, TLS termination, public-facing on `:443`.
- Hermes knowledge index sidecar, per tenant, populated at upload time.
- Admin UI (web) for Stephen: tenant list, intake review, config editor, test-interaction console, audit log view.
- Customer-facing intake form (thin lead-capture surface; no customer login in v0).
- Inbound channel adapters in v0: webchat only. Google Business Messages and SMS are config-toggleable but not implemented in v0 unless a pilot customer specifically needs them.

**New dependencies:**

- `@paperclipai/hermes-local` (already exists in the Paperclip platform).
- A single Postgres 16 image.
- Single VPS (~$20-40/month range), TLS via Let's Encrypt.
- Backblaze B2 bucket for offsite backup (low cost, pay-as-you-go).

**Out of scope for v0** (called out so we don't drift):

- Customer login / customer dashboard.
- Per-tenant billing, metering, quotas.
- Per-tenant model selection or fine-tuning.
- Persistent per-tenant agent workers / processes.
- Schema-per-tenant isolation.
- Kubernetes, multi-region, zero-downtime deploys.
- S3 / external object storage as primary store.
- Real Sentry / Datadog / observability stack.
- Multi-agent fan-out (multiple personas per business).
- GDPR hard-delete tooling (archive only).
- Per-tenant custom tool authoring (fixed ~6-tool whitelist in v0).