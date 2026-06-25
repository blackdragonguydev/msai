# Tasks — v0 Multi-tenant Hermes-agent Platform

## 1. Repo, CI, and deployment scaffold

- [ ] 1.1 Create the `msai` repo under `stephenthedev` (or transfer staging repo `blackdragonguydev/msai`) and initialize the Node 22 + TypeScript backend with a sensible base layout.
- [ ] 1.2 Add Postgres 16 to a Docker Compose file with a persistent volume and a dedicated `hermes` service user.
- [ ] 1.3 Add Nginx to Docker Compose with a TLS-terminating reverse proxy and a single Let's Encrypt cert renewal job.
- [ ] 1.4 Add GitHub Actions: on every PR run lint, typecheck, unit tests, and integration tests against a throwaway Postgres container.
- [ ] 1.5 Add GitHub Actions deploy job: on merge to `main`, SSH to the VPS, run `pg_dump` pre-deploy, then `docker compose pull && docker compose up -d`, then a `curl` health check post-deploy.
- [ ] 1.6 Provision the VPS: Docker installed, `hermes` user created, `/var/lib/hermes/` directory tree created, DNS A record pointed, Let's Encrypt cert issued.
- [ ] 1.7 Configure nightly backup: `pg_dump` + tar of `/var/lib/hermes/tenants/` to a Backblaze B2 bucket, 14-day retention.

## 2. Tenant data model + isolation helpers

- [ ] 2.1 Define the `tenants` table: `id`, `slug`, `display_name`, `status` enum (`prospect` / `intake_received` / `configuring` / `active` / `paused` / `archived`), `owner_user_id` (nullable), timestamps, `created_by_agent_id`.
- [ ] 2.2 Add `tenant_id` to every domain table; add a database migration that creates the index on every `tenant_id`.
- [ ] 2.3 Implement the `withTenant(tenantId, fn)` helper in the application layer; emit a lint rule that flags any direct table access that doesn't go through it.
- [ ] 2.4 Add `tenant_configs`, `tenant_config_versions`, `tenant_knowledge_files`, `tenant_integrations`, `tenant_conversations`, `tenant_messages`, `tenant_audit_events` tables per spec.
- [ ] 2.5 Encrypt integration credentials at rest (AES-GCM, key from env var); never log credentials.
- [ ] 2.6 Add audit-log middleware that records every config save, activate, pause, archive, and integration credential change with `actor`, `before`, `after`, and timestamp.
- [ ] 2.7 Add integration tests that prove every endpoint enforces `tenant_id` scoping (e.g., a request for tenant A returns no rows for tenant B).

## 3. Per-tenant config schema + versioning

- [ ] 3.1 Author the v0.1 JSON Schema for `tenant_configs` covering persona, tools, knowledge, integrations, channels.
- [ ] 3.2 Implement save-as-new-version semantics: every PUT creates a new `tenant_config_versions` row; activation promotes a version.
- [ ] 3.3 Implement rollback: a "restore version N" action sets the active config pointer back to version N.
- [ ] 3.4 Reject saves that don't validate against the current schema; return a structured error to the admin UI.

## 4. Intake form + consultation review UI

- [ ] 4.1 Build the customer-facing intake form: business name, industry, owner + role, hours, address + service area, top-5 questions, channels today, desired integrations, tone preference, hard guardrails.
- [ ] 4.2 Build the admin UI tenant list view with status filters and quick actions (pause / archive).
- [ ] 4.3 Build the Stephen-facing consultation review screen: intake answers on the left, live config preview on the right.
- [ ] 4.4 Add a "test query" box on the consultation screen that issues a real `hermes_local` invocation against the in-progress config and streams the response.
- [ ] 4.5 Add save-version and activate buttons with explicit confirmation; show the active version and prior versions side-by-side.

## 5. Hermes integration via `hermes_local`

- [ ] 5.1 Implement the `/v1/tenants/{slug}/interact` endpoint that loads the tenant's active config, builds a `hermes_local` adapter invocation, and streams the response.
- [ ] 5.2 Inject integration credentials at call time only; never persist them in the adapter's working memory beyond the request; never log them.
- [ ] 5.3 Persist the conversation and message rows (`tenant_conversations`, `tenant_messages`) per interaction.
- [ ] 5.4 Wire audit-log entries for every invocation with `actor`, `tenant_id`, `config_version_id`, `request_summary`, `latency_ms`, `outcome`.
- [ ] 5.5 Implement pause semantics: a paused tenant returns HTTP `423 Locked` with a tenant-specific "we're temporarily unavailable" message.
- [ ] 5.6 Implement archive semantics: archived tenants are hidden from active lists but their config and conversations are retained.
- [ ] 5.7 Pin the `@paperclipai/hermes-local` adapter version; add an integration test that locks the adapter contract (request shape, response shape, error shapes).

## 6. Knowledge ingestion (per-tenant)

- [ ] 6.1 Implement the knowledge-file upload endpoint: write to `/var/lib/hermes/tenants/{tenant_id}/knowledge/` with directory permissions `0700`.
- [ ] 6.2 Implement chunk + embed at upload time; persist chunks and embeddings in `tenant_knowledge_files`.
- [ ] 6.3 Wire the knowledge index lookup into the `hermes_local` invocation so `retrieve-on-demand` returns `top_k` chunks for the in-flight request.

## 7. Inbound channel: webchat (v0 default)

- [ ] 7.1 Implement the webchat inbound endpoint and the embeddable JS snippet a tenant can drop on their website.
- [ ] 7.2 Verify end-to-end: a real webchat message hits `/v1/tenants/{slug}/interact`, the agent responds, and the conversation is persisted.

## 8. Verification — one real pilot customer

- [ ] 8.1 Recruit one pilot small local business (warm intro or local network — CEO-led).
- [ ] 8.2 Stephen runs the consultation flow; the tenant goes `intake_received` → `configuring` → `active`.
- [ ] 8.3 Run the pilot for 2 weeks; capture ≥20 real customer interactions through the agent.
- [ ] 8.4 Verify zero cross-tenant data leaks via the integration tests in 2.7 plus a manual cross-tenant probe.
- [ ] 8.5 Verify Stephen can update the agent's config from the admin UI without engineer involvement.
- [ ] 8.6 Capture before/after "level-up" story and any platform gaps; iterate follow-up changes into v1.