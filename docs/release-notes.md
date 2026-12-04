# Release Notes

Highlights from recent EpidBot releases. For the full change history see the [repository commits](https://github.com/Deeplearn-PeD/EpiDBot/commits/main).

## December 2026 (v2.10)

### Care-Queue Prioritisation — from waiting list to auditable schedule (Pro)

A complete toolkit for hospital waiting lists: **14 tools** that validate referral data, measure the harm of waiting, score priority, optimise the schedule and brief the secretariat.

- **Validation with privacy screening** (LGPD): direct identifiers — names, birth dates, CPF/CNS — are refused by column name *or* value; only pseudonymous ids enter the tools
- **Harm of waiting** from a cause-specific competing-risks model; **priority index** (weighted sum, MAUT, TOPSIS, VIKOR, PROMETHEE) with weight-sensitivity analysis and exact **Shapley explanations** per referral
- **Slot allocation by MILP** with equity constraints enforced *in the model*, an automatic fairness audit and a **refusal path**: an allocation that breaches the tolerance and worsens a protected group relative to first-come-first-served comes back marked *refused* — fix the budget or the policy, never the tolerance
- **Pathway scheduling with zero precedence violations** (verified over 10 000 randomised instances), **discrete-event simulation**, head-to-head discipline comparison with acceptance checks, **backtesting** against your own history (doubly-robust estimates with confidence intervals), **NSGA-II trade-off search** over the policy weights and a reproducible **policy report** (markdown + figures)
- **Governance built in**: weight sets recorded with provenance, run manifests with input hashes/seed/solver status, and an implementation-readiness checklist covering committee approval, priority-inflation monitoring and shadow-mode pilots
- **Validated at scale**: 100 000 referrals × 200 facilities × 52 periods inside the test suite, with the solver time budget honoured

👉 Full guide: [Care-Queue Prioritisation Tools](tools/care-queue-tools.md) · readiness checklist in the [EpiDBot repository](https://github.com/Deeplearn-PeD/EpiDBot/blob/main/docs/queue-policy-readiness-checklist.md)

### Ready-to-Use Surveillance Datasets (epidatasets)

**32 new download tools** (Pro; SRAG open to all plans) over curated extracts: SRAG/Sivep-Gripe (Brazil), OpenDengue (40+ countries), Swiss BAG, Japan IDWR, Hong Kong CHP, China CDC Weekly (articles, respiratory sentinel, ILI, notifiable diseases), Singapore MOH/NEA and Malaysia MOH — atomic parquet writes, catalogued automatically, and never silently replaced with synthetic sample data.

👉 Full list: [International Data Tools](tools/international-data.md)

### Under the hood

- Scale fixes: eligibility derived per key (34 s → 1 s at 100 k referrals), decomposed cost terms instead of an 8 GB dense tensor, sparse lazy equity constraints (HiGHS time limits are now honoured) and the orchestrator charging the whole sub-problem solve to its budget
- The fairness audit tests the max–min wait ratio on **unrounded** group means, so solutions sitting exactly on a binding equity constraint are no longer refused by rounding noise

## November 2026 (v2.9)

### Run analyses on your own computer — the Local Sandbox (Pro)

A small Docker *connector* on the user's machine dials **out** to the server (no open ports, no router changes); `execute_python_code` / `execute_sql_query` then run locally, with datasets prefetched and figures uploaded back into the session workspace. Guided setup in **Settings → Integrations → Local sandbox**, automatic recommendation when analyses exhaust the server sandbox, and an admin overview with an audit trail.

### Knowledge base: every format, knowledge graphs, session memory

Word, PowerPoint, Excel, Outlook, HTML, CSV, JSON/XML, notebooks and EPUB join PDF as embeddable sources; interactive knowledge graphs (Louvain communities, provenance, natural-language queries) and per-session memory graphs the agent can query; wiki navigation and citations fixed.

### Admin and analytics

All usage becomes a browsable **knowledge graph** with exploratory reports; **usage trends** (concept mentions over time, dataset access by source); an **admin MCP server** so external agents can operate EpidBot through scoped `mk_` keys with live role checks and a full audit log.

### Chat, agent and reliability

Image attachments with vision answers; streamed task plans; scheduled recurring reports; QGIS/GeoLibre plugin context recognition; git commit/push tools. The sandbox **heals itself** (automatic restart on the memory-wedge failure), runs with a scoped API token, and publishes multi-arch images to `ghcr.io`.

👉 Full guide: [Admin MCP Server](admin/mcp-server.md)

## October 2026 (v2.8)

### Academic Discount: Self-Service Claims with Admin Review

Users who don't have a verified email on an academic domain can now **claim the 50% academic discount** directly from **Settings > Plan**:

- The claim requires a **verified email address** and records `academic_status='requested'` — a pending state that never unlocks the discount by itself and is never overwritten by automatic academic-email validation
- Every **active admin is emailed** the claimant's profile details (institution, location, ORCID, Google Scholar, plan, member-since) with a link to the admin panel; email failures never break the claim
- Admins grant or revoke via the new **graduation-cap button** in the users table (or `PUT /admin/users/{id}/academic`). **Granting emails the user** so the review has a visible outcome; revocation stays silent
- Discount semantics are unchanged: the 50% academic discount still beats (never stacks with) the 30% annual-commitment discount, and is applied automatically at checkout

### Admin Override: Plans That Never Expire

The admin users table now has a **"never expires" checkbox** in the Plan column:

- While set, the plan ignores `plan_expires_at` entirely — no downgrade by the subscription-expiry job, no grace-period semantics in quota or feature gating
- Rejected on Free plans (nothing to pin); **automatically cleared** when a user is downgraded to free or a payment is refunded, so a revoked plan can't stay pinned
- API: `PATCH /admin/users/{id}/plan/never-expires` with `{"never_expires": true|false}`

### Fixed: API-Key Chats Failing with UnboundLocalError

Bare API-key chats (`POST /api/v1/chat` with an `X-API-Key`) failed with *"cannot access local variable 'ModelRequest'"*. A conditional in-function import made `ModelRequest` function-local but unbound whenever no profile/style/document context was attached — which is exactly the API-key path. The import is now unconditional at the top of both the sync and streaming chat paths, with regression tests guarding against reintroduction.

### Admin MCP Server for External Agents

EpidBot now ships a **Model Context Protocol server** that lets an external agent query the administrative subsystem and execute admin actions — designing marketing campaigns, creating ads, sending emails, refreshing user profiles — from any MCP-capable client.

- Streamable-HTTP endpoint at `/api/v1/mcp`, opt-in via `mcp.enabled` in `config.yaml`
- Dedicated `mk_` admin keys (`scope='admin_mcp'`) with the owner's admin role re-checked on every request — demoting an admin revokes MCP access instantly
- 24 tools: read-only analytics plus campaign/ad/email actions; real-email actions require an explicit `confirm=true`
- Every mutation is written to a new `admin_audit_log` table (actor, key, action, target, result)
- DNS-rebinding protection on by default — production must list its domain in `mcp.allowed_hosts`

👉 Full guide: [Admin MCP Server](admin/mcp-server.md)

### User Country Inference in the Admin Panel

The **Country** column in the admin users table now shows the best available localization estimate per user instead of only the (mostly empty) self-reported profile field:

1. **Confirmed** — the user-entered profile country (high confidence)
2. **Chat** — a country inferred by the LLM profiling pipeline from chat history (institutions, cities, municipalities), stored in a separate `country_llm` column so user data stays sacred
3. **Email** — the country-code TLD of the email domain (`@fiocruz.br` → Brazil, `.ac.uk` → UK; free-mail providers ignored)
4. **Language** — the UI language, only for unambiguous locales (`pt-BR`, `zh-CN`)

The table renders a colored provenance dot with a tooltip, and the "top countries" stats chart aggregates with the same rules. Backfill by running **Admin → Profiles → update** (or wait for the scheduled profile cycle).

### Edge TTS: Free Neural Voices by Default

The default text-to-speech engine is now **Microsoft Edge neural voices** (`edge-tts`) — free, no API key. Voice selection is **language-aware**: the server detects the message language and picks a matching neural voice from a curated catalog covering all interface languages (pt-BR, English, Spanish, Chinese, Arabic).

- OpenAI and local Piper engines remain one-click fallbacks in the admin panel
- Gift (group-invite) accounts included; STT/dictation is unchanged

### Group Invites: Plans Now Revert on Time

Fixed a bug where accounts created through **admin group invites** kept their gifted plan past the expected date:

- The invited plan duration is now stored per invite (`plan_duration_days`, default 30) instead of a hardcoded interval, and the admin form exposes it explicitly
- Gifted plans **no longer receive the 7-day grace period** — they revert to free exactly at expiry (paid subscriptions keep the grace window, since real payments deserve the benefit of the doubt)
- If the user subscribes themselves, renewal works normally and grace applies again

### Also in this release

- Admin MCP key management endpoints (`POST/GET/DELETE /admin/mcp-keys`)
- Per-invite plan duration badge and form field in the admin UI (all 5 UI languages)
- Email-country badges and tooltips in the admin users table (5 languages)
- `admin_audit_log` table for traceability of MCP-triggered actions
- New endpoints: `POST /payments/academic-claim`, `GET /payments/discount-status`, `PUT /admin/users/{id}/academic`, `PATCH /admin/users/{id}/plan/never-expires`
- Admin UI (all 5 UI languages): academic-discount grant/revoke action and never-expire checkbox in the users table; academic-claim button and under-review badge in Settings > Plan

## September 2026

- **Group invites with gifted subscriptions**: admins can create invite links (in the Groups tab) that add redeemers to a group and gift a chosen plan (Pro/Max/Team) — with a configurable link validity, usage cap and now a configurable plan duration
- **Subscription expiry automation**: expired paid plans downgrade to free automatically after a grace period, with a notification email
