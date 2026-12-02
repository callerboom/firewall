# PatchShield Enterprise — Complete Project Explanation & Architecture Guide

> **PatchShield** is an AI-assisted, SMB-friendly **Web Application Firewall (WAF) & Autonomous Virtual Patching Gateway** designed to close the 45–60 day zero-day patching gap down to under 2 minutes, while keeping false positives near zero through a **Prove-then-Patch** verification pipeline.

---

## 1. Problem Statement & Core Idea

Small and Medium Businesses (SMBs) run web stores and APIs without dedicated 24/7 SecOps teams, creating three critical gaps:

1. **The Patch Lag Window (45–60 Days):** Between public CVE disclosure and an upstream vendor release/deployment, internet-facing endpoints remain exposed to automated exploit kits.
2. **Brittle Legacy WAFs & ReDoS Risks:** Traditional regex-based WAFs suffer from false positives (blocking legitimate shoppers) and catastrophic regex backtracking (ReDoS) that can spike CPU to 100%.
3. **SecOps Jargon Barrier:** Traditional dashboards emit technical alerts that non-specialist store owners cannot act upon.

**How PatchShield Solves This:**
- Sits in front of the target web application (`http://localhost:9000`) as a **non-blocking reverse proxy gateway** (`http://localhost:8000`).
- Runs a **multi-tier inspection pipeline** combining an in-memory packet filter, sliding-window rate limiter, honeypot/GeoIP pre-filters, ReDoS-safe virtual patch rules, 20 attack-specific defense modules, and a 23-feature Random Forest ML classifier.
- Automates virtual patch generation via an **OODA Agent Loop** (`Observe -> Decide -> Act -> Report`) and validates every patch through a **6-stage Prove-then-Patch lifecycle** (`EXPLOIT -> REPLAY -> SHADOW -> CANARY -> ENFORCE`, with automatic rollback on false positives).
- Syncs confirmed hostile IPs down to the **OS Kernel Firewall** (Windows Filtering Platform via `netsh` / Linux Netfilter `iptables` & eBPF/XDP).
- Presents telemetry in **Dual Mode** (*Shopkeeper Simple Mode* vs *SecOps Advanced Mode*) with **English, Tamil, and Hindi** localization.

---

## 2. End-to-End Request Inspection Pipeline

Every request entering the gateway via `/proxy/{site_id}/{path}` or `/_proxy/{path}` is processed by `ReverseProxyHandler.forward_request` in `backend/app/gateway/proxy.py` in strict latency-first order:

```text
Incoming HTTP Request (:8000)
   │
   ├─► [Tier 0] LowLevelPacketFilter (packet_filter.py)
   │     └─ O(1) banned IP/CIDR check (kv_cache) + weaponized scanner UA drop
   │        (masscan, zgrab, shodan, nmap, nikto, dirbuster, gobuster, acunetix)
   │        ──► Instant HTTP 403 + Connection: close
   │
   ├─► [Tier 0.5] Sliding-Window Rate Limiter (kv_cache.py)
   │     └─ In-memory 100 req / 60s sliding window per client IP
   │        ──► HTTP 429 Too Many Requests + Retry-After
   │
   ├─► [Pre-Filters] Honeypot & GeoIP (honeypot.py, geoip.py)
   │     ├─ Honeypot trap paths (e.g. /.env, /wp-admin) ──► HTTP 404 + TrafficLog
   │     └─ GeoIP / blocked subnet check ──► HTTP 403
   │
   ├─► [Tier 1] Scoped Virtual Patch Engine (rules/engine.py + normalizer.py + redos_guard.py)
   │     ├─ Multi-layer normalization (recursive URL decode, HTML unescape, \uXXXX, \xXX, /*..*/, Base64)
   │     ├─ ReDoS AST verification before regex compile + 50ms timeout guard
   │     └─ Mode execution:
   │           • SHADOW / MONITOR: Log match, allow traffic (200)
   │           • CANARY: Enforce on deterministic 5% IP hash bucket
   │           • ENFORCED: Block with HTTP 403 + bilingual explanation
   │
   ├─► [Tier 2] 20 Attack-Specific Defense Modules (modules/manager.py)
   │     └─ Short-circuit priority evaluation across 20 specialized modules
   │        ──► HTTP 403 MODULE_BLOCKED
   │
   ├─► [Tier 3] 23-Feature ML Anomaly Classifier (ml/model_runner.py + ml/extractor.py)
   │     └─ Random Forest (`data/models/model.pkl`) + Isolation Forest (`iso_model.pkl`)
   │        evaluating payload entropy, special-character ratios, and token indicators
   │
   └─► [Upstream Forward] StreamingReverseProxy (gateway/streaming_proxy.py)
         └─ Chunked HTTPX connection-pooled proxy to upstream app (e.g. :9000)
```

---

## 3. Core Architecture Subsystems

### A. 5-Track Systems Engineering Foundation
| Track | Module | Engineering Purpose |
| :--- | :--- | :--- |
| **Track 1: Streaming Reverse Proxy** | `backend/app/gateway/streaming_proxy.py` | Connection-pooled `httpx.AsyncClient` (`max_connections=1000`, `max_keepalive_connections=200`), RFC hop-by-hop header stripping, and client IP extraction (`CF-Connecting-IP`, `X-Real-IP`, `X-Forwarded-For`). |
| **Track 2: ReDoS-Proof Rule Engine** | `backend/app/rules/redos_guard.py`, `backend/app/rules/engine.py` | Static AST inspection via Python `sre_parse` to reject nested/unbounded quantifiers like `(a+)+` before compilation, paired with bounded execution (`safe_regex_matcher`). |
| **Track 3: In-Memory KV & Rate Store** | `backend/app/core/kv_cache.py` | Thread-safe in-memory store for O(1) TTL key-value lookups, IP & CIDR ban lists, sliding-window rate limiting, and token buckets without DB roundtrips. |
| **Track 4: Isolated Exploit Sandbox** | `backend/app/pipeline/isolated_sandbox.py` | `IsolatedExploitRunner` executes exploit payload verification in ephemeral temp directories with stripped sensitive environment variables (`SECRET_KEY`, `DATABASE_URL`, tokens) and a 2s CPU timeout. |
| **Track 5: Low-Level Packet Filter** | `backend/app/gateway/packet_filter.py` | Early drop before body parsing or upstream forwarding for banned IPs/CIDRs and known aggressive scanner user-agents. |

### B. Hybrid User-Space + OS Kernel Filtering
- **L7 Inspection (`backend/app/gateway/`)**: Deep HTTP inspection (query params, JSON/form bodies, headers, obfuscation unwrapping) occurs in user-space because L3/L4 kernel packet filters cannot parse SQLi/XSS/JSON payloads.
- **OS Kernel Enforcement (`backend/app/network/kernel_filter.py` & `xdp_firewall.c`)**:
  - **Windows**: `OSKernelFirewall` injects inbound block rules via `netsh advfirewall firewall add rule` (Windows Filtering Platform).
  - **Linux**: Supports `iptables` Netfilter drops and includes an eBPF/XDP kernel C program (`xdp_firewall.c`) for NIC-level `XDP_DROP`.
  - When `kv_cache.ban_ip(...)` is triggered (or via `POST /api/v1/kernel/ban`), the IP is synchronized into both the fast in-memory cache and the OS kernel firewall.

### C. Autonomous OODA Agent & Prove-then-Patch Lifecycle
1. **OODA Loop (`backend/app/agent/loop.py` — `PatchShieldAgent.run_ooda_cycle`)**:
   - **Observe**: Matches protected site inventory against offline NVD/CISA KEV/EPSS feeds (`backend/app/intel/matching.py`).
   - **Decide**: Identifies `AFFECTED` CVEs lacking an active rule and maps endpoint/parameter targets from rule templates (`backend/app/rules/templates.py`).
   - **Act**: Synthesizes a `VirtualPatchRule` (`DRAFT`) and runs the Prove-then-Patch pipeline up to `SHADOW` mode.
   - **Report**: Records an `AgentAction` and creates bilingual English + Tamil (`explanation_en`, `explanation_ta`) alerts, keeping Stage 5 (`ENFORCED`) gated behind owner approval (`REQUIRE_OWNER_APPROVAL_FOR_ENFORCE=true`).
2. **Prove-then-Patch Lifecycle (`backend/app/pipeline/stepper.py`)**:
   - `STAGE_1_EXPLOIT` (`sandbox.py`): Confirms known exploit payloads are blocked (`SANDBOX_OK`).
   - `STAGE_2_REPLAY` (`replay.py`): Replays historical benign traffic to verify false-positive rate stays below threshold (`AUTO_ROLLBACK_FP_THRESHOLD`).
   - `STAGE_3_SHADOW`: Logs matches passively on live traffic without blocking customers.
   - `STAGE_4_CANARY`: Enforces blocking on 5% of client IPs (deterministic MD5 bucket).
   - `STAGE_5_ENFORCE`: Full production enforcement across 100% of traffic.

### D. 20 Attack-Specific Defense Modules
Seeded in `backend/app/main.py` and orchestrated in priority sequence by `AttackDefenseManager` (`backend/app/modules/manager.py`):

| # | Key | Module File | Protection Focus |
| :---: | :--- | :--- | :--- |
| 1 | `proto_abuse` | `proto_abuse.py` | Illegal HTTP methods & null-byte protocol abuse |
| 2 | `smuggling` | `smuggling.py` | HTTP Request Smuggling (CL/TE desync) & CRLF header splitting |
| 3 | `ddos` | `ddos.py` | Flood protection & per-IP rate limiting |
| 4 | `bot` | `bot_scraper.py` | Malicious scanners & automated scraper signatures |
| 5 | `recon` | `recon.py` | Sensitive file reconnaissance (`.env`, `.git`, backups) |
| 6 | `brute` | `brute_force.py` | Login/auth endpoint brute-force throttling |
| 7 | `sqli` | `sqli.py` | SQL Injection (`UNION SELECT`, tautologies, SQL comments) |
| 8 | `xss` | `xss.py` | Cross-Site Scripting (`<script>`, event handlers, polyglots) |
| 9 | `path` | `path_traversal.py` | Path Traversal & Local File Inclusion (`../`, `..\`) |
| 10 | `cmd` | `cmd_injection.py` | OS Command Injection (shell metacharacters & binaries) |
| 11 | `ssrf` | `ssrf.py` | Server-Side Request Forgery (loopback, private CIDRs, cloud metadata) |
| 12 | `xxe` | `xxe.py` | XML External Entity DTD & `SYSTEM` identifier attacks |
| 13 | `ssti` | `ssti.py` | Server-Side Template Injection (Jinja/Twig/Mako expressions) |
| 14 | `deserial` | `deserial.py` | Insecure Deserialization (Python pickle, PHP serialize, Java gadgets) |
| 15 | `redirect` | `redirect.py` | Open Redirects & untrusted protocol schemes |
| 16 | `csrf` | `csrf.py` | Cross-Site Request Forgery & origin verification |
| 17 | `nosql` | `nosql.py` | NoSQL Operator Injection (`$gt`, `$ne`, `$where`, `$regex`) |
| 18 | `ldap` | `ldap.py` | LDAP filter injection & wildcard abuse |
| 19 | `graphql` | `graphql.py` | GraphQL introspection & recursive query depth limits |
| 20 | `mass_assign` | `mass_assign.py` | Mass Assignment (`isAdmin`, `role`) & parameter pollution |

---

## 4. Repository Structure

```text
firewall/
├── backend/
│   ├── requirements.txt            # FastAPI, SQLAlchemy, aiosqlite, scikit-learn, pytest, etc.
│   ├── app/
│   │   ├── main.py                 # FastAPI entrypoint, startup DB seeding, API & proxy routes
│   │   ├── agent/                  # Autonomous OODA virtual-patching agent
│   │   ├── api/                    # REST endpoints (/api/v1/auth, sites, rules, cve, traffic, etc.)
│   │   ├── core/                   # Config, async SQLite DB, JWT/bcrypt security, i18n, kv_cache
│   │   ├── gateway/                # Reverse proxy, streaming proxy, packet filter, honeypot, GeoIP
│   │   ├── intel/                  # Offline NVD/KEV/EPSS cache sync & CVE exposure matching
│   │   ├── locales/                # Backend localization helpers
│   │   ├── ml/                     # 23-feature extractor & Random Forest / Isolation Forest runner
│   │   ├── models/                 # SQLAlchemy ORM models (User, Site, VirtualPatchRule, etc.)
│   │   ├── modules/                # 20 attack defense modules + AttackDefenseManager
│   │   ├── network/                # OS kernel firewall sync (WFP/Netfilter) & eBPF xdp_firewall.c
│   │   ├── notifications/          # Telegram, SMTP email, and webhook alert dispatcher
│   │   ├── pipeline/               # Prove-then-Patch stepper, sandbox, replay, isolated_sandbox
│   │   ├── reporting/              # ReportLab PDF compliance/security report generator
│   │   ├── rules/                  # ReDoS AST guard, multi-pass normalizer, rule engine & templates
│   │   ├── schema_learning/        # Request schema validation helpers
│   │   └── schemas/                # Pydantic request/response schemas
│   └── tests/                      # Pytest suite (systems tracks, kernel filter, phases 2–7, i18n)
├── frontend/                       # React 19 + TypeScript + Vite + Tailwind CSS dashboard
│   ├── src/
│   │   ├── App.tsx                 # Protected routes (Dashboard, Sites, Rules, ProvePatch, DemoLab...)
│   │   ├── components/             # Bento grid dashboard, TopBar, Sidebar, Breadcrumbs
│   │   ├── context/                # AuthContext, ThemeContext, LanguageContext, ModeContext
│   │   ├── i18n/                   # English (en.json), Tamil (ta.json), Hindi (hi.json)
│   │   ├── pages/                  # All 16 dashboard & security management views
│   │   └── services/api.ts         # Axios client targeting backend API
│   └── package.json
├── demo_lab/
│   ├── app.py                      # Vulnerable SMB Demo Store (:9000) for live exploit comparison
│   └── attack_simulator.py         # Automated attack simulation script
├── data/
│   ├── models/                     # Pre-trained ML weights (model.pkl, iso_model.pkl)
│   ├── fonts/                      # NotoSans Tamil & Devanagari fonts for PDF reports
│   ├── nvd_cache.json              # Offline vulnerability feed cache
│   └── patchshield.db              # SQLite database (auto-initialized & seeded on startup)
├── docs/
│   ├── PROJECT_EXPLANATION.md      # This architecture & implementation guide
│   └── TRANSLATION_REVIEW.md       # English / Tamil / Hindi translation review catalog
├── locales/                        # Top-level i18n translation catalogs (en.json, hi.json, ta.json)
├── scripts/                        # Catalog builder & 20-module seed utilities
├── desktop_app.py                  # Native OS Desktop wrapper (PyWebView + System Tray + Toasts)
├── print_live_logs.py              # CLI traffic & database verification script
├── docker-compose.yml              # 3-container orchestration (backend, frontend, demo-store)
├── Dockerfile.backend              # Python 3.11 FastAPI backend image
├── Dockerfile.frontend             # Node 20 build + Nginx SPA server image
├── nginx.conf                      # Nginx configuration for frontend container
├── INSTALL_DEPENDENCIES.bat        # Windows dependency installer
├── RUN_PATCHSHIELD.bat             # Windows 3-terminal launcher
├── START_PATCHSHIELD.bat           # Windows launcher + auto-browser open
├── start_patchshield_desktop.bat   # Windows native desktop app launcher
└── run_patchshield.sh              # Linux/macOS Docker or local launcher
```

---

## 5. Quick Run & Verification Guide

### Option A: Windows 1-Click Launch
```cmd
INSTALL_DEPENDENCIES.bat
START_PATCHSHIELD.bat
```
Or launch the native desktop window:
```cmd
start_patchshield_desktop.bat
```

### Option B: Manual 3-Service Run
```bash
# 1. Start Vulnerable Demo Store (:9000)
python -m uvicorn demo_lab.app:app --port 9000

# 2. Start PatchShield Gateway & API (:8000)
python -m uvicorn app.main:app --app-dir backend --port 8000

# 3. Start React Dashboard (:5173)
npm --prefix frontend run dev
```

### Option C: Docker Compose
```bash
docker-compose up --build -d
```
- **Dashboard:** `http://localhost:3000` (Docker) or `http://localhost:5173` (Vite Dev)
- **API Docs (Swagger):** `http://localhost:8000/docs`
- **Vulnerable Demo Store:** `http://localhost:9000`
- **Default Login:** `admin` / `Admin@123!`

### Running Backend Tests
```bash
cd backend
python -m pytest tests/ -v
```
