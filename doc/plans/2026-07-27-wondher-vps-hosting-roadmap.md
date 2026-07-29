# Wondher Digital LTDA — Paperclip VPS Hosting Roadmap

Status: Design / roadmap
Date: 2026-07-27
Owner: Brian Mendes (Wondher Digital LTDA)
Scope: Fork `paperclipai/paperclip` → `wondher/paperclip` (branch `master`)

## 1. Purpose

Turn this fork into a hosted, secure orchestration platform that the Wondher Digital LTDA team uses to run multi-agent projects at scale. The goal is **not** to build a new product from scratch — Paperclip already ships Docker, Compose stacks, Quadlet units, an authenticated deployment mode, and an embedded-or-external PostgreSQL story. The work is to (a) validate the orchestration loop for Wondher's real workflows, (b) deploy a hardened instance on a VPS, and (c) operate it with low overhead.

This document is the design contract. Each phase has its own implementation plan when we start it.

## 2. Non-Goals

- Multi-tenant SaaS, billing, public onboarding, marketplace distribution.
- Forking the product into a separate commercial offering without first reviewing the upstream license.
- Replacing the Paperclip control-plane semantics (single-assignee, atomic checkout, budget hard-stop, etc.).

If any of these become goals later, this plan is revised before any implementation.

## 3. Inventory — What Already Exists

Do not rebuild these. Reuse.

| Concern | Existing artifact |
|---|---|
| Container build | `Dockerfile` (multi-stage `base → deps → build → production → cloud-plugins → cloud`) |
| Single-container stack | `docker/docker-compose.quickstart.yml` (embedded PGlite) |
| Full stack | `docker/docker-compose.yml` (server + Postgres 17) |
| Untrusted review | `docker/docker-compose.untrusted-review.yml` |
| Linux service | `docker/quadlet/{paperclip.pod,paperclip.container,paperclip-db.container}` (Podman + systemd) |
| Auth modes | `local_trusted`, `authenticated/private`, `authenticated/public` (see `doc/DEPLOYMENT-MODES.md`) |
| Auth stack | Better Auth sessions, `bootstrap-ceo`, browser claim flow, rate limiting |
| Secrets | `local_encrypted` (master.key) or AWS Secrets Manager; strict mode opt-in |
| DB | Embedded PostgreSQL via PGlite (dev) or external via `DATABASE_URL` (prod) |
| DB backups | Automatic logical backups on timer; configurable retention |
| CLI ops | `paperclipai onboard / doctor / run / configure / db:backup / worktree` |
| Hot-restart deploys | `request-hot-restart.ts` + `hot-restart-report.json` adoption flow |

## 4. Phased Plan

Three independent phases. Each delivers value on its own and is reversible. Start with Phase 1; do not advance until its exit criteria are met.

### Phase 1 — Local Validation

**Goal:** Prove the orchestration loop works for Wondher-style multi-agent projects before paying for any infrastructure.

**Why first:** The cheapest place to discover a tool/model/workflow mismatch is local PGlite. Deploying first mixes validation with production incidents.

**Steps:**

1. Clean dev baseline on `master` of the fork.
   ```sh
   pnpm install
   rm -rf data/pglite ~/.paperclip/instances/default/db
   pnpm dev
   ```
2. Smoke health:
   ```sh
   curl http://localhost:3100/api/health        # {"status":"ok"}
   curl http://localhost:3100/api/companies     # []
   ```
3. Create the first Wondher company through the board UI at `http://localhost:3100`.
4. Configure agents using the built-in adapters that match the Wondher stack:
   - `claude_local` / `codex_local` for CLI agents running on the same machine
   - `hermes_local` and `hermes_gateway` for Hermes local/gateway runs
   - `openclaw_gateway` for remote workers (optional)
5. Seed a small but real project: 1 company, 2-3 agents, 3-5 issues, 1 budget. Run heartbeats against tasks that produce concrete artifacts (e.g., a doc, a small code change) so we can inspect the run transcript, activity log, and cost rollup.
6. Exercise the governance surfaces at least once each: pause/resume an agent, approve/reject a hire, hit the budget hard-stop, run the task watchdog flow.
7. Validate artifact upload end-to-end with `skills/paperclip/scripts/paperclip-upload-artifact.sh` so the deliverable path works before we ship.

**Exit criteria (all required):**
- Orchestration loop runs end-to-end on a real Wondher task with at least two agents.
- Cost events show up in agent/task/project/company rollups.
- Budget hard-stop pauses work as designed.
- One artifact is uploaded and visible on the issue.
- No unexplained errors in the dev server log.

**Reusable, not disposable:** the company/agent/issue configuration created here is the seed for Phase 2's snapshot, so we are not retyping it on the VPS.

### Phase 2 — Secure VPS Deploy

**Goal:** One authenticated Paperclip instance on a Wondher VPS, reachable only over HTTPS, with encrypted secrets and automated backups.

**Stack decisions (recommended defaults, revisable at Phase 2 start):**

| Decision | Recommendation | Rationale |
|---|---|---|
| Runtime | Docker Compose (`docker/docker-compose.yml`) | Already supported, health-checked Postgres dependency, lowest operational surprise |
| Database | External PostgreSQL (the `db` service) | Production-grade, backup-friendly, matches the full Compose |
| Auth mode | `authenticated/private` | Login required but low-friction private-host trust |
| Reachability | `server.bind=loopback` behind reverse proxy | Canonical public-host pattern; security boundary at the proxy |
| Reverse proxy | Caddy | Automatic HTTPS via Let's Encrypt, small config, no certs to manage manually |
| Network exposure | Tailscale (primary) + optional Caddy public hostname | Zero-inbound-port posture by default; public only if a web client is needed |
| Secrets | `.env` on the VPS, `PAPERCLIP_SECRETS_STRICT_MODE=true` | Matches `DEPLOYMENT-MODES.md` defaults for authenticated mode |
| API keys for providers | `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` etc. via `.env`, never in image | Already supported by entrypoint |
| Storage provider | `local_disk` initially | Path of least resistance; revisit if uploads grow |
| Backups | Built-in DB timer + offsite copy (S3-compatible or Borg) | Local backups alone are not DR |

**Steps (high level — detailed plan written when Phase 2 starts):**

1. Provision VPS (Linux, 2 vCPU / 4 GB minimum for a small team; scale later).
2. Harden baseline: non-root user, SSH key-only, `ufw` default-deny inbound, `fail2ban`, unattended-upgrades.
3. Install Docker + Compose plugin (or Podman if preferred — Quadlet units already exist).
4. Clone this fork to `/opt/paperclip` (or `$HOME/paperclip`).
5. Create `/etc/paperclip/env` (or `~/.paperclip-env`) with `BETTER_AUTH_SECRET`, `PAPERCLIP_TOOL_ACTION_SIGNING_SECRET`, `PAPERCLIP_PUBLIC_URL`, provider API keys. Strict mode on.
6. Bring up the full stack:
   ```sh
   docker compose -f docker/docker-compose.yml --env-file /etc/paperclip/env up -d --build
   ```
7. Front it with Caddy (auto-HTTPS) or Tailscale Serve. Confirm `https://paperclip.<wondher-domain>` loads and the bootstrap claim flow runs in the browser.
8. Run `pnpm paperclipai doctor` from the VPS clone to verify mode-aware checks pass.
9. Seed the VPS database from the Phase 1 snapshot via backup-restore (not `worktree init`, which is for local dev worktrees):
   ```sh
   # On the Phase 1 machine
   pnpm paperclipai db:backup
   scp data/backups/<latest-dump>.sql <vps-user>@<vps>:/tmp/

   # On the VPS, restore into the running Postgres service
   docker compose -f docker/docker-compose.yml exec -T db \
     psql -U paperclip -d paperclip < /tmp/<latest-dump>.sql
   ```
   Skip this step if you prefer a clean VPS instance — Phase 1 only validated the loop; the seed is a convenience, not a requirement.
10. Confirm hot-restart deploy mechanism works (Phase 3 will rely on it).

**Exit criteria:**
- Instance reachable only over HTTPS, login required.
- `doctor` reports no critical failures.
- A real heartbeat run completes on the VPS with provider keys in strict mode.
- Backup timer fires at least once and a restore-drill succeeds in a throwaway container.
- Secrets file is on the box, not in the repo, and strict mode is enforced.

### Phase 3 — Operate and Harden

**Goal:** Make the deployment boring: monitored, alerted, updatable, recoverable.

**Concerns:**

- **Updates:** Pin to fork `master` tags; subscribe to upstream security advisories; use watchtower only for the proxy, never for the app. Use the hot-restart flow (`request-hot-restart.ts` + `hot-restart-report.json`) for zero-or-near-zero-downtime rebuilds.
- **Monitoring:** Uptime Kuma (or equivalent) hitting `/api/health`; alert on `db-backup-to-s3.failure` marker; alert on `lostRunIds` in the hot-restart report.
- **Alerting:** Email or Telegram; page on health-check failure for > 2 minutes or any `lostRunIds` entry.
- **Backups:** Keep the built-in timer; add offsite (S3-compatible or Borgbase) at least daily; retain per `DEVELOPING.md` defaults; monthly restore drill.
- **Runbook:** A short markdown covering: deploy, hot-restart, rollback, restore, rotate `BETTER_AUTH_SECRET` (with session invalidation caveat), rotate provider keys, respond to a security advisory.
- **Security advisories:** Use the `deal-with-security-advisory` skill when applicable; do not patch unilaterally without the advisory workflow.
- **Cost discipline:** Watch the cost rollups monthly; tune budgets before they hard-stop real work unexpectedly.

**Exit criteria (ongoing):**
- First monthly restore drill passes.
- Runbook exists and is linked from this plan.
- Monitoring + alerting are green for two consecutive weeks of normal use.

## 5. Risks

| Risk | Mitigation |
|---|---|
| Upstream license / trademark issues if scope creeps toward SaaS | Non-goal section; revisit explicitly before any productization |
| Provider key leak via `.env` | Strict mode on; `.env` chmod 600; never bake into image; rotate on incident |
| `lostRunIds` after a hot-restart deploy | Treat any entry as a continuity failure; runbook mandates recovery before declaring deploy complete |
| Embedded-vs-external DB confusion | Phase 1 uses PGlite only; Phase 2 uses external Postgres from day 1, no in-place migration |
| Fork drift from upstream | Periodically rebase on upstream `master`; keep Wondher changes identified and re-appliable |
| Backups that never restore | Monthly restore drill in throwaway container is an exit criterion, not an aspiration |

## 6. Decisions Deferred to Phase Start

These are intentionally not pre-committed; revisit at the start of each phase with the then-current state of the fork and the VPS:

- Docker vs Podman (Quadlet) for Phase 2
- Caddy vs Tailscale-only exposure for Phase 2
- `local_disk` vs S3-compatible storage provider for Phase 2
- Borg vs restic vs S3-direct for Phase 3 offsite backups
- Uptime Kuma vs Prometheus + Alertmanager vs external uptime SaaS for Phase 3

## 7. Relationship to Other Docs

- `doc/GOAL.md` — what Paperclip is for; this plan does not change that.
- `doc/DEPLOYMENT-MODES.md` — authoritative for auth/exposure semantics; this plan conforms.
- `doc/DEVELOPING.md` — authoritative for dev workflow, hot-restart, backups, secrets; this plan conforms.
- `doc/DOCKER.md` — authoritative for container/Compose/Quadlet specifics; this plan conforms.
- `AGENTS.md` §10 — PR requirements apply to every change in the Wondher fork.
