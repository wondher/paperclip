# Wondher Digital LTDA — Fork + VPS Hosting (Paperclip + CloudPanel + Supabase)

Status: Executable plan
Date: 2026-07-29
Owner: Brian Mendes (Wondher Digital LTDA)
Supersedes: `doc/plans/2026-07-27-wondher-vps-hosting-roadmap.md` (phase model retained; this plan adds fork setup, CloudPanel+Supabase architecture, and concrete VPS commands)
Scope: Fork `paperclipai/paperclip` → `wondher/paperclip`, deployed on a single Linux VPS with CloudPanel + Supabase self-hosted as the Paperclip database.

## 1. Purpose

Stand up a self-hosted Paperclip instance for Wondher Digital LTDA to orchestrate multi-agent projects at scale, where:

- the **codebase lives in a Wondher-owned fork** that the company evolves per need (following `AGENTS.md` §10 PR requirements),
- the **database is Supabase self-hosted** running on the same VPS,
- the **reverse proxy / SSL / panel is CloudPanel**, and
- the whole stack runs on a single Linux VPS (Debian 12 or Ubuntu 22.04+).

## 2. Decisions Locked In

| Decision | Value | Why |
|---|---|---|
| Codebase source | Fork `paperclipai/paperclip` → `wondher/paperclip` (branch `master`) | Company owns its code destiny; aligns with the actual local checkout history |
| VPS OS | Debian 12 or Ubuntu 22.04+ (either works) | Both supported by CloudPanel; Paperclip `Dockerfile` is Debian-based |
| Database | Supabase self-hosted Postgres (port 5432 internal) | User decision: Supabase IS the Paperclip database |
| Reverse proxy | CloudPanel (manages nginx + Let's Encrypt) | User choice for hosting panel |
| Paperclip exposure | `server.bind=loopback` behind CloudPanel nginx reverse proxy | Canonical public-host pattern from `doc/DEPLOYMENT-MODES.md` |
| Auth mode | `authenticated/private` | Login required, low-friction private-host trust |

## 3. Architecture — One VPS, Three Cooperating Stacks

```
┌──────────────────────────────────────────────────────────────────┐
│ VPS (Debian 12 / Ubuntu 22.04+) — min 8 GB RAM, 4 vCPU, 80 GB SSD │
│                                                                  │
│  Internet ──443──▶ CloudPanel nginx (owns :80/:443, Let's Encrypt)│
│                         │                                        │
│                         │ reverse proxy vhost                    │
│                         ▼                                        │
│                  ┌──────────────────┐   ┌─────────────────────┐  │
│                  │ Paperclip        │   │ Supabase self-host  │  │
│                  │ (Docker, :3100)  │   │ (Docker compose,    │  │
│                  │                  │   │  Kong :8000,        │  │
│                  │ DATABASE_URL ────┼──▶│  Postgres :5432)    │  │
│                  │                 DB│   │                     │  │
│                  └──────────────────┘   └─────────────────────┘  │
│                         │                                        │
│                         │ shared Docker network: wondher-net     │
│                         └────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────────┘
```

**Key integration points:**

1. **CloudPanel nginx → Paperclip:** create a CloudPanel vhost of type **Reverse Proxy** (not a PHP site) pointing `paperclip.<wondher-domain>` → `http://127.0.0.1:3100`. CloudPanel issues and renews the Let's Encrypt cert for the public hostname.
2. **Paperclip → Supabase Postgres:** both run in Docker on the same VPS. Two viable connection patterns (decide at Phase 2):
   - **Option A (recommended):** shared Docker network `wondher-net`; Paperclip connects to Supabase's `db` service hostname (e.g. `http://db:5432` or the Supabase `db` service name) over the internal network. No port exposed to host. **Both Compose projects must declare the same external network.**
   - **Option B (simpler, less isolated):** Supabase exposes Postgres 5432 to the host loopback (`127.0.0.1:5432`); Paperclip uses Docker's host-gateway mapping so `DATABASE_URL` points at `host.docker.internal:5432` (add `extra_hosts: [ "host.docker.internal:host-gateway" ]` to the Paperclip service). Plain `127.0.0.1` inside a container refers to the container itself, not the host — this is the #1 Docker networking mistake to avoid.
3. **Supabase Studio** (the dashboard, port 8000 via Kong) is optional — accessible via another CloudPanel reverse proxy vhost or SSH tunnel, not publicly exposed by default.

### 3.1 Resource Budget (honest)

| Component | RAM | Notes |
|---|---|---|
| Supabase self-hosted (all components) | ~3–4 GB | Official min 4 GB; Kong + analytics are the heavy parts |
| Paperclip server + adapter CLIs | ~1–1.5 GB | Node server + Claude/Codex CLIs if local adapters run on the VPS |
| CloudPanel (nginx + PHP-FPM + MySQL) | ~0.5 GB | PHP-FPM/MySQL are CloudPanel defaults; mostly idle if unused |
| OS + Docker daemon | ~1 GB | |
| **Total realistic floor** | **~6–8 GB** | **Recommend buying 8 GB RAM / 4 vCPU / 80 GB SSD VPS** |

If local adapter runs (Claude/Codex CLIs executing on the VPS) or multiple concurrent heartbeats run, head toward **16 GB RAM**.

## 4. Compatibility — Verified

| Claim | Evidence |
|---|---|
| Paperclip runs on Debian/Ubuntu Linux | `Dockerfile` base is `node:lts-trixie-slim` (Debian); Quadlet/systemd units shipped in `docker/quadlet/` |
| Supabase Postgres is compatible with Paperclip's Drizzle schema | Paperclip requires only `pg_trgm` + `fuzzystrmatch` extensions (verified in `packages/db/src/migrations/0051`, `0080`) — both ship with standard Postgres and Supabase |
| CloudPanel supports Debian 12 and Ubuntu 22.04+ | CloudPanel install docs; standard supported OS list |
| No exotic extensions needed | No `pgcrypto`, `postgis`, `pgvector`, or `uuid-ossp` references in migrations |

## 5. Phased Execution

Each phase is independently valuable and reversible. Do not advance until exit criteria pass.

### Phase 0 — Fork Setup (Wondher-owned codebase)

**Goal:** Establish the Wondher fork so all later work lands there under the PR requirements of `AGENTS.md` §10.

**Steps:**

1. Create GitHub account/org for Wondher (if not exists) — confirm exact name.
2. Fork `paperclipai/paperclip` → `wondher/paperclip` via GitHub UI or:
   ```sh
   gh repo fork paperclipai/paperclip --clone=false
   ```
3. Set the fork's default branch to `master` (matches upstream).
4. In the new fork, enable GitHub Actions (forks disable Actions by default — flip the switch in the fork's Actions tab).
5. Clone the fork locally and configure remotes:
   ```sh
   git clone https://github.com/wondher/paperclip.git
   cd paperclip
   git remote add upstream https://github.com/paperclipai/paperclip.git
   git remote -v  # confirm origin=wondher, upstream=paperclipai
   ```
6. Add CI secrets to the fork (repo Settings → Secrets) if the workflow needs them (e.g., npm registry tokens for lockfile regeneration per `DEVELOPING.md`).
7. Open the first PR into `master` of the fork: a README note marking it as the Wondher fork and pointing to this plan doc. Use `.github/PULL_REQUEST_TEMPLATE.md` — fill **all** sections including **Model Used**.

**Exit criteria:**
- `wondher/paperclip` exists on GitHub with Actions enabled.
- Local clone has `origin` → Wondher fork, `upstream` → `paperclipai/paperclip`.
- First PR merged using the full PR template.

**Fork maintenance discipline (ongoing):**
- All Wondher changes go through PRs following `AGENTS.md` §10 (Thinking Path, What Changed, Verification, Risks, Model Used, Checklist).
- Periodically rebase on upstream `paperclipai/paperclip` to pull fixes.
- `pnpm-lock.yaml` is owned by CI on `master` — do not commit it in PRs (`DEVELOPING.md`).

### Phase 1 — Local Validation (on your Mac)

**Goal:** Prove the orchestration loop works for Wondher-style multi-agent projects before paying for a VPS.

**Steps:**

1. Clean dev baseline on the Wondher fork:
   ```sh
   cd ~/Developer/GitHub/paperclip
   pnpm install
   rm -rf data/pglite ~/.paperclip/instances/default/db
   pnpm dev
   ```
2. Smoke health:
   ```sh
   curl http://localhost:3100/api/health
   curl http://localhost:3100/api/companies
   ```
3. Create the first Wondher company via the board UI at `http://localhost:3100`.
4. Configure 2–3 agents with the adapters you actually use (e.g., `claude_local`, `codex_local`, `gemini_local`).
5. Seed a small real project: 1 company, 2–3 agents, 3–5 issues, 1 budget. Run heartbeats against tasks that produce concrete artifacts.
6. Exercise governance once each: pause/resume agent, approve/reject hire, hit budget hard-stop, trigger task watchdog.
7. Validate artifact upload: `skills/paperclip/scripts/paperclip-upload-artifact.sh`.

**Exit criteria:**
- Orchestration loop runs end-to-end with ≥2 agents on a real task.
- Cost events appear in agent/task/project/company rollups.
- Budget hard-stop pauses work.
- One artifact uploaded and visible on the issue.
- Take a DB backup for use as the VPS seed: `pnpm paperclipai db:backup`.

### Phase 2 — VPS Provision + CloudPanel + Supabase

**Goal:** Stand up Supabase self-hosted and CloudPanel on the VPS, verified independently before adding Paperclip.

**VPS baseline:**

1. Provision Debian 12 or Ubuntu 22.04+ VPS, min **8 GB RAM / 4 vCPU / 80 GB SSD**.
2. Create non-root sudo user `wondher`; disable root SSH and password SSH.
3. Baseline hardening:
   ```sh
   sudo apt update && sudo apt -y full-upgrade
   sudo apt install -y ufw fail2ban unattended-upgrades curl ca-certificates
   sudo ufw default deny incoming && sudo ufw default allow outgoing
   sudo ufw allow 22/tcp
   sudo ufw allow 80/tcp
   sudo ufw allow 443/tcp
   sudo ufw enable
   sudo dpkg-reconfigure -plow unattended-upgrades
   ```

**CloudPanel install:**

4. Install CloudPanel (official installer for Debian/Ubuntu — use the command current at install time from cloudpanel.io). This installs nginx, MySQL, PHP-FPM, and the panel on `https://<vps-ip>:8443`.
5. Log in to CloudPanel, create a vhost of type **Reverse Proxy**:
   - Domain: `paperclip.<wondher-domain>` (configure DNS A record first)
   - Reverse Proxy URL: `http://127.0.0.1:3100`
   - Enable Let's Encrypt SSL (CloudPanel issues + auto-renews)
6. (Optional) Second reverse-proxy vhost for Supabase Studio on a subdomain like `db.<wondher-domain>` → `http://127.0.0.1:8000`, protected by CloudPanel basic-auth or IP allowlist.

**Supabase self-hosted install:**

7. Install Docker Engine + Compose plugin on the VPS:
   ```sh
   curl -fsSL https://get.docker.com | sudo sh
   sudo usermod -aG docker wondher
   # log out and back in for group change
   ```
8. Clone the Supabase Docker repo and configure:
   ```sh
   git clone --depth 1 https://github.com/supabase/supabase ~/supabase
   cd ~/supabase/docker
   cp .env.example .env
   # Edit .env: set strong POSTGRES_PASSWORD, JWT_SECRET, ANON_KEY, SERVICE_ROLE_KEY
   # per Supabase docs (generate keys from your JWT_SECRET via the docs)
   ```
9. Create the Paperclip database inside Supabase Postgres:
   ```sh
   docker compose exec db psql -U postgres -c "CREATE DATABASE paperclip;"
   docker compose exec db psql -U postgres -d paperclip -c \
     "CREATE EXTENSION IF NOT EXISTS pg_trgm; CREATE EXTENSION IF NOT EXISTS fuzzystrmatch;"
   ```
10. Bring Supabase up:
    ```sh
    docker compose up -d
    docker compose ps  # confirm all services healthy
    ```

**Exit criteria (Phase 2 part A):**
- `https://panel.<wondher-domain>` loads CloudPanel with valid cert.
- `docker compose ps` shows all Supabase services up.
- `psql` into the `paperclip` database succeeds and both extensions exist.
- CloudPanel reverse-proxy vhost for `paperclip.<wondher-domain>` is created (will 502 until Phase 3 brings Paperclip up).

### Phase 3 — Deploy Paperclip on the VPS

**Goal:** Paperclip running in Docker, connected to Supabase Postgres, behind CloudPanel.

**Steps:**

1. Clone the Wondher fork onto the VPS:
   ```sh
   git clone https://github.com/wondher/paperclip.git ~/paperclip
   cd ~/paperclip
   ```
2. Create the Paperclip env file (never commit; chmod 600):
   ```sh
   install -m 600 /dev/null ~/paperclip.env
   # Edit ~/paperclip.env:
   #   DATABASE_URL=postgres://postgres:<POSTGRES_PASSWORD>@<supabase-db-host>:5432/paperclip
   #     where <supabase-db-host> is:
   #       - "db" if using shared Docker network wondher-net (Option A)
   #       - "host.docker.internal" if Supabase Postgres is published on host 127.0.0.1:5432 (Option B)
   #     NEVER "127.0.0.1" from inside the Paperclip container — that refers to the container itself.
   #   BETTER_AUTH_SECRET=$(openssl rand -hex 32)
   #   PAPERCLIP_TOOL_ACTION_SIGNING_SECRET=$(openssl rand -hex 32)
   #   PAPERCLIP_PUBLIC_URL=https://paperclip.<wondher-domain>
   #   PAPERCLIP_DEPLOYMENT_MODE=authenticated
   #   PAPERCLIP_DEPLOYMENT_EXPOSURE=private
   #   PAPERCLIP_SECRETS_STRICT_MODE=true
   #   OPENAI_API_KEY=sk-...        (if running local adapters)
   #   ANTHROPIC_API_KEY=sk-...     (if running local adapters)
   ```
3. Bring Paperclip up using the full Compose stack, but **without** its own `db` service (Supabase owns Postgres now). Create a local override. Note: Docker Compose does not expand `~` in paths — use an absolute path for `env_file`:
   ```sh
   # docker/docker-compose.wondher.yml
   services:
     server:
       build: { context: .., dockerfile: Dockerfile }
       ports: [ "127.0.0.1:3100:3100" ]
       env_file: [ "/home/wondher/paperclip.env" ]   # absolute; no ~ expansion in Compose
       environment:
         DATABASE_URL: ${DATABASE_URL}
         PORT: "3100"
         SERVE_UI: "true"
       volumes: [ "paperclip-data:/paperclip" ]
       restart: unless-stopped
   volumes:
     paperclip-data:
   ```
   Start it (the `--env-file` flag is interpreted by the shell, so `~` works here):
   ```sh
   docker compose -f docker/docker-compose.wondher.yml --env-file ~/paperclip.env up -d --build
   ```
4. Confirm CloudPanel proxy reaches it: `curl -I https://paperclip.<wondher-domain>/api/health` → `200 {"status":"ok"}`.
5. Run doctor from the VPS clone:
   ```sh
   pnpm install --frozen-lockfile
   pnpm paperclipai doctor
   ```
6. Bootstrap the first admin via the browser claim flow (`authenticated/private` supports it) or CLI fallback:
   ```sh
   pnpm paperclipai auth bootstrap-ceo
   ```
7. (Optional) Seed from the Phase 1 backup:
   ```sh
   # Copy the Phase 1 backup to the VPS, then restore into Supabase Postgres
   docker compose -f ~/supabase/docker/docker-compose.yml exec -T db \
     psql -U postgres -d paperclip < /tmp/paperclip-seed.sql
   ```
8. Confirm a real heartbeat run completes on the VPS with provider keys in strict mode.

**Exit criteria:**
- `https://paperclip.<wondher-domain>` loads Paperclip UI over HTTPS.
- Login works; first admin claimed.
- `doctor` passes with no critical failures.
- Heartbeat run completes against Supabase Postgres.
- Reverse proxy serves UI + API on the same origin.

### Phase 4 — Operate, Harden, Back Up

**Goal:** Boring production: monitored, alerted, recoverable.

- **Backups:** keep Paperclip's built-in DB timer (configure via `paperclipai configure --section database`); add offsite copy of Supabase Postgres dumps (S3-compatible or Borgbase) at least daily; monthly restore drill.
- **Monitoring:** Uptime Kuma (or equivalent) hitting `/api/health`; alert on `db-backup-to-s3.failure` marker file; alert on any `lostRunIds` in `$PAPERCLIP_HOME/hot-restart-report.json`.
- **Updates:** pin to Wondher fork tags; subscribe to upstream security advisories; use hot-restart flow (`request-hot-restart.ts` + `hot-restart-report.json`) for near-zero-downtime rebuilds — treat any `lostRunIds` as a continuity failure.
- **Alerting:** email or Telegram; page on health failure > 2 min or any `lostRunIds`.
- **Supabase updates:** follow Supabase self-hosted upgrade docs; snapshot Postgres before each upgrade; never `latest` tag in production (pin versions).
- **Runbook:** short markdown covering deploy, hot-restart, rollback, restore, secret rotation, responding to a security advisory (use `deal-with-security-advisory` skill). Link from this plan.
- **Security advisories:** use `deal-with-security-advisory` skill when applicable; do not patch unilaterally.

**Exit criteria (ongoing):**
- First monthly restore drill passes.
- Runbook exists and is linked from this plan.
- Monitoring + alerting green for two consecutive weeks.

## 6. Decisions Deferred (revisit at Phase start)

- **Docker network pattern for Supabase→Paperclip:** shared network `wondher-net` vs `127.0.0.1:5432` port publishing (Phase 2).
- **Supabase Studio exposure:** none / SSH-tunnel / second reverse-proxy vhost (Phase 2).
- **Offsite backup target:** Borgbase vs S3-compatible vs restic to B2 (Phase 4).
- **Monitoring stack:** Uptime Kuma vs Prometheus+Alertmanager vs external uptime SaaS (Phase 4).
- **VPS provider:** Hetzner / DigitalOcean / OVH / other — no technical dependency, pick on price+latency.
- **Whether local adapter CLIs run on the VPS** (affects RAM sizing and whether `OPENAI_API_KEY`/`ANTHROPIC_API_KEY` live on the box).

## 7. Risks

| Risk | Mitigation |
|---|---|
| Three stacks (CloudPanel + Supabase + Paperclip) competing for nginx/ports on one VPS | Clear ownership: CloudPanel owns `:80/:443`; Paperclip binds `127.0.0.1:3100` only; Supabase Postgres binds internal/`127.0.0.1` only; Supabase Kong `:8000` optionally reverse-proxied |
| RAM exhaustion with Supabase + Paperclip + CloudPanel on one box | Size VPS at 8 GB minimum; 16 GB if local adapters run; monitor and alert on memory |
| Supabase upgrades break Paperclip schema compatibility | Both extensions (`pg_trgm`, `fuzzystrmatch`) are stable core Postgres; snapshot before every Supabase upgrade; never `latest` tag |
| `BETTER_AUTH_SECRET` rotation invalidates all sessions | Document in runbook; rotate only during maintenance window; expect re-login storm |
| `lostRunIds` after hot-restart deploy | Treat any entry as continuity failure; recovery before deploy-complete declaration |
| Provider key leak via `.env` | Strict mode on; chmod 600; never bake into image; rotate on incident |
| Fork drift from upstream `paperclipai/paperclip` | Periodic rebase; keep Wondher changes identified and re-appliable |
| CloudPanel Reverse Proxy vhost is advanced config | Phase 2 verifies the proxy vhost reaches Paperclip before declaring deploy done |
| Backups that never restore | Monthly restore drill is an exit criterion, not aspiration |

## 8. Relationship to Other Docs

- `doc/GOAL.md` — Paperclip's purpose; unchanged.
- `doc/DEPLOYMENT-MODES.md` — authoritative for auth/exposure semantics; this plan conforms.
- `doc/DOCKER.md` — authoritative for container/Compose specifics; this plan extends with a Wondher-specific Compose override (no Paperclip-owned `db` service).
- `doc/DEVELOPING.md` — authoritative for dev workflow, hot-restart, backups, secrets; this plan conforms.
- `AGENTS.md` §10 — PR requirements apply to every change in the Wondher fork.
- `doc/plans/2026-07-27-wondher-vps-hosting-roadmap.md` — superseded by this plan; kept for history.

## 9. Open Questions (need answers before Phase 2 execution)

1. **Wondher GitHub account/org name** (for the fork URL).
2. **VPS provider + plan** (Hetzner CX32/CAX32, DigitalOcean, OVH?).
3. **Domain** configured for the Wondher Paperclip instance (`paperclip.<domain>`).
4. **DNS provider** (for Let's Encrypt DNS-01 if HTTP-01 via CloudPanel is insufficient).
5. **Do local adapter CLIs run on the VPS**, or do agents phone home from elsewhere? (Decides RAM sizing and whether provider keys live on the box.)
6. **Supabase Studio exposure** — public subdomain (second reverse proxy), SSH tunnel only, or skip?
