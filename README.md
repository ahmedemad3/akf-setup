# 🏭 Architecture Knowledge Factory (AKF v4.3.1) — MCP Setup & Usage Guide

**Turn your AI coding assistant into a Principal Solution Architect.**

AKF is an MCP-powered architecture engine that plugs directly into **Cursor, Claude Code, Antigravity, Codex, and OpenCode**. Instead of letting AI guess your database schema, skip security, or hallucinate generic UI, AKF injects battle-tested production blueprints, trade-off decisions, security & performance gates, and living-architecture governance at every step of your project.

---

## 🎯 What AKF Actually Does (Core Capabilities)

### 1. 🏗️ Build Production Systems from Scratch (Idea → Verified Code)
Give AKF a 2-sentence product idea. It selects the exact backend, frontend, and infra modules you need, walks you through real architectural trade-offs (`[A]/[B]/[C]` choices with clear recommendations), and generates a zero-contradiction blueprint:
- Executable **PostgreSQL `SCHEMA.sql`** (with Row-Level Security, indexes, triggers, and constraints)
- Complete **OpenAPI 3.1 `API.yaml`** contract
- **C4 Architecture (`SAD.md`)**, **Business Requirements (`BRD.md`)**, and **User Journeys**
- **1,002+ Test Scenarios (`TC-*`)** and a **Sprint-by-Sprint Implementation Plan**

### 2. 🔬 X-Ray & Rescue Existing Codebases (Brownfield Audit)
Point AKF at any existing repository—even legacy or vibe-coded apps. Without touching a single line of code, AKF:
- Scans your routes, models, auth, Docker, and CI setup
- Pinpoints architectural flaws, **race conditions, partial-failure bugs**, and security holes with exact **`file:line` evidence**
- Generates an **As-Is Architecture (`SAD.md`)** and a **Zero-Breaking-Change Remediation Plan** broken into safe sprints

### 3. 🧩 Drop-In Enterprise Modules into Existing Apps
Already have a working app and just need to add **Payments**, **Multi-Tenant RBAC**, **Notifications**, or an **Audit Trail**? AKF scans your current stack, prunes what you don't need, and integrates *only* that single module cleanly into your existing codebase.

### 4. 🛡️ Pre-Release Security Gate (`GATE 4` — `GO / NO-GO`)
Before you ship to production, AKF runs **GATE 4**:
- Auto-generates a **`THREAT-MODEL.md`** from your codebase
- Audits every endpoint, auth flow, and Docker/CI config against production guardrails & OWASP API Top 10
- Automatically integrates with **Cloudflare's `security-audit` skill** if installed locally (never auto-fetches without consent), or runs AKF's built-in security engine
- Delivers a clear **`GO` or `NO-GO (BLOCKED)`** release verdict with smallest-effective fixes

### 5. ⚡ Pre-Production Performance & Query Gate (`GATE 5` — `GO / NO-GO`)
Stops apps that pass local demos from crashing on Day 1 of production traffic:
- Locks 3 mandatory baseline metrics first: **Concurrent Users / Peak RPS**, **Target SLA** (`p95`, `p99`, error rate), and **Expected Table Volumes**
- Generates **2 separate reports**:
  - **`/doc/GATE5-LOAD-TEST-REPORT.md`:** Runnable **`k6` / `JMeter`** scripts derived from your real endpoints + SLA capacity projection & bottleneck proof (`file:line`)
  - **`/doc/GATE5-DB-PERFORMANCE-REPORT.md`:** Audits both **Raw SQL** and **ORM queries** (Prisma, TypeORM, Mongoose, JPA) for `N+1`, unbounded `OFFSET`, missing covering indexes, and `Seq Scan` / `COLLSCAN` with `EXPLAIN ANALYZE` & non-blocking index fixes

### 6. 🔄 Living Architecture Decision Pivot (`akf_pivot_decision`) — *Upgraded in `v4.3.1`*
When business requirements change months after launch, AKF prevents architecture drift, breaking changes, and **stale-context poisoning** (where future AI agents accidentally read old decisions or lingering comments and build against them):
- Reads your locked decisions from `architecture/GATE2-ALIGNMENT-LOCK.md` (you don't need to remember question IDs)
- Computes the full **Blast Radius Matrix** across `SCHEMA.sql`, `API.yaml`, `security_issues.md`, `test_scenarios.md`, `scripts/akf-fitness-check.mjs`, and source files
- **Repo-Wide Stale-Reference Sweep (`v4.3.1`):** Runs a repo-wide `grep`/search for keywords of the reversed decision across **code comments** (`//`, `/* */`, `#`, `TODO`) and **unmanaged docs outside `/doc/*`** (READMEs, onboarding notes, wikis), listing every `file:line` match in the Blast Radius for mandatory cleanup
- Writes **`/doc/PIVOT-MIGRATION-PLAN.md`** with a zero-downtime **Expand-and-Contract Migration Sprint** and instant rollback plan
- Enforces **`HARD STOP — PIVOT APPROVAL`** before touching a single line of code
- **Post-Approval Lock Hygiene (`v4.3.1`):** Once approved, moves the reversed decision inside `architecture/GATE2-ALIGNMENT-LOCK.md` into a dedicated **`## Superseded Decisions (DO NOT IMPLEMENT)`** section linked to the new active decision & migration plan, and cleans up all flagged stale comments/docs so no future agent builds against the old decision

### 7. 🏛️ Executable Architecture Fitness CI (`Sprint 0`)
Protects your architecture against rot on every future Pull Request—with **zero tokens and zero external MCP calls in CI**:
- Auto-generates local **`.github/workflows/akf-fitness.yml`** + **`scripts/akf-fitness-check.mjs`** derived strictly from your project's `/doc/*` contracts
- Automatically blocks any PR that breaks active guardrails, drops RLS on `tenant_id`, introduces invalid OpenAPI specs, or removes required `TC-*` tests

### 8. 🎨 Anti-AI-Slop Frontend & Mobile Architecture
Stops AI from generating generic purple-gradient templates. AKF locks your `tokens.css`, 12 reusable UI primitives, domain-native layouts, full **RTL/LTR Arabic & English** support, 4-state async screens (loading/empty/error/success), and OWASP MASVS v2 Mobile/PWA security.

### 9. 🚦 Guarded Sprint Execution (No Runaway AI)
- **Zero Context Bloat:** Lazy-loads compact `< 8 KB` specs (strictly 1 component per turn) so your AI stays sharp and cheap on tokens.
- **Mandatory Human Checkpoints (`HARD STOP`):** The AI never jumps ahead without your approval.
- **Sprint Exit Verification (`[A]/[B]/[C]/[D]/[E]`):** At the end of every sprint, AKF stops and lets you run API/Headless tests (`[A]`), Real Browser E2E (`[B]`), Skip (`[C]`), **Security Diff Review (`[D]`)**, or **Performance & Query Audit (`[E]`)**.

---

## 🎯 ماذا يقدم AKF فعلياً؟ (المشكلة والحل)

### 1. 🏗️ بناء أنظمة إنتاجية من الصفر (من الفكرة إلى كود موثّق)
- **المشكلة:** لما تطلب من الـ AI يبني سيستم من الصفر، بيخمّن شكل الـ Database ويفوّت الـ Trade-offs والـ Edge Cases، فتلاقي الملفات متناقضة والسيستم بيتفكك أول ما يكبر.
- **الحل مع AKF:** بتديله فكرة المشروع في سطرين، فيختار المكونات اللي محتاجها بالظبط، ويمشي معاك في قرارات معمارية واضحة (`[A]/[B]/[C]`)، ويولّد Blueprint متكامل بدون تناقض يشمل: `SCHEMA.sql` جاهز للتنفيذ، عقد `API.yaml`، مستندات `SAD.md` و `BRD.md` و `User Journeys`، وأكتر من `1,002` سيناريو اختبار (`TC-*`) مع خطة Sprints واضحة.

### 2. 🔬 فحص وإنقاذ المشاريع القائمة (Brownfield X-Ray)
- **المشكلة:** لما يكون عندك ريبو شغال بالفعل (أو مشروع اتبنى بـ Vibe Coding) وعايز تعرف مشاكله قبل ما يقع، مراجعة الـ AI العادية بتكون سطحية ومليانة كلام عام من غير أدلة.
- **الحل مع AKF:** بدون ما يلمس سطر كود واحد، بيفحص الريبو بالكامل ويلقط الثغرات المعمارية والأمنية ومشاكل التزامن بدليل صريح (`file:line`)، ويطلعلك توصيف للوضع الحالي (`SAD.md`) وخطة إصلاح مقسّمة على Sprints بدون ما تكسر حاجة شغالة.

### 3. 🧩 دمج مكون واحد داخل مشروع قائم (Drop-In Modules)
- **المشكلة:** لو عندك سيستم شغال وعايز تضيف فيه ميزة كبيرة زي الدفع أو الصلاحيات أو الإشعارات، الـ AI غالباً بيبوظ الـ Stack الموجود أو يضيف حاجات مش محتاجها.
- **الحل مع AKF:** بيفحص الـ Stack الحالي بتاعك، يشيل أي حاجة مش لازماك، ويدمج المكون اللي اخترته بس بشكل نظيف ومتوافق مع كودك القائم.

### 4. 🛡️ بوابة الأمان قبل الإطلاق (`GATE 4` — `GO / NO-GO`)
- **المشكلة:** الأمان دايماً بيتأجل لآخر لحظة، ولما تسأل الـ AI يراجع الأمان بيديك نصايح عامة مش مربوطة بكودك الفعلي.
- **الحل مع AKF:** قبل الـ Production، بيولّد `THREAT-MODEL.md` لمشروعك، ويفحص الـ Endpoints والـ Auth وإعدادات الـ Docker/CI ضد معايير الأمان (مع دمج تلقائي لـ Cloudflare `security-audit` لو متسطب عندك)، ويديك حكم نهائي واضح: **`GO`** أو **`NO-GO (BLOCKED)`**.

### 5. ⚡ بوابة الأداء والاستعلامات قبل الإطلاق (`GATE 5` — `GO / NO-GO`)
- **المشكلة:** السيستم بيبقى شغال زي الفل في الـ Demo على 10 صفوف ومستخدم واحد، وأول يوم Production بيقع بسبب استعلام بطيء أو غياب Index أو ضغط مستخدمين.
- **الحل مع AKF:** بيثبّت معاك الأول حجم الضغط والـ SLA وحجم البيانات المتوقعة، ويطلعلك تقريرين منفصلين: تقرير Load Testing بسكربتات `k6`/`JMeter` جاهزة، وتقرير أداء Database بيفحص استعلامات الـ SQL والـ ORM ويكشف الاختناقات مع حكم نهائي **`GO / NO-GO`**.

### 6. 🔄 تعديل القرارات المعمارية بعد الإطلاق (`akf_pivot_decision`) — *مُحدّث في `v4.3.1`*
- **المشكلة 1 (Architecture Drift):** بعد شهرين من الإطلاق البيزنس بيتغير وتحتاج تعدّل قرار أساسي؛ لو طلبت من الـ AI يعدّله مباشرة هيعمل Drift ويكسر الـ Production أو يطرد المستخدمين.
- **المشكلة 2 (تسمّم السياق — Stale Decisions & Comments):** حتى بعد تغيير القرار، أي AI Agent جديد ممكن يقرأ القرار القديم في ملف الـ Lock أو يلقط **كومنت قديم جوه الكود (`TODO` / `//`)** أو ملف توثيق منسي برّه `/doc/*` ويبني عليه وهو مقتنع إنه صح!
- **الحل مع AKF (`v4.3.1`):**
  1. بيقرأ قراراتك المقفولة أوتوماتيك، يحسب نطاق التأثير الكامل (**Blast Radius**) على الداتابيز والـ API والأمان والاختبارات، ويكتبلك خطة ترحيل آمنة بدون Downtime في `/doc/PIVOT-MIGRATION-PLAN.md`، ويقف عند `HARD STOP` لحد ما توافق.
  2. **مسح شامل للريبو (`Repo-Wide Stale-Reference Sweep`):** بيعمل `grep` على كلمات القرار القديم في **كومنتات الكود** و **ملفات التوثيق برّه `/doc/*`** ويدرج كل نتيجة (`file:line`) في جدول الـ Blast Radius عشان تتنضّف إجبارياً وقت الترحيل.
  3. **عزل القرارات الملغية (`Superseded Decisions Lock`):** بعد موافقتك، بينقل القرار القديم داخل `GATE2-ALIGNMENT-LOCK.md` لقسم منفصل **`## Superseded Decisions (DO NOT IMPLEMENT)`** مع ربطه بالقرار الجديد، عشان مفيش أي Agent مستقبلي يبني عليه أبداً.

### 7. 🏛️ حارس المعمارية الآلي مع كل PR (`Executable Architecture Fitness CI`)
- **المشكلة:** حتى لو بنيت مشروع نضيف 100%، بعد كام شهر أي تعديل يدوي مستعجل أو ديفلوبر جديد ممكن يكسر قواعد المعمارية والأمان في الـ PR من غير ما حد ياخد باله.
- **الحل مع AKF:** في `Sprint 0` بيولّد حارس آلي محلي داخل ريبو مشروعك (بدون توكنز وبدون اعتماد على سيرفرات خارجية) بيشتغل مع كل Pull Request ويرفض أي تعديل يكسر الـ Guardrails أو الـ RLS أو عقد الـ API أو يمسح اختبارات مطلوبة.

### 8. 🎨 واجهات Frontend و Mobile بدون AI Slop
- **المشكلة:** الـ AI لما بيبني واجهات بيطلّع قوالب مكررة وشكلها بدائي، وبينسى دعم العربي (RTL/LTR) وحالات التحميل والأخطاء.
- **الحل مع AKF:** بيثبّت نظام تصميم متماسك (`tokens.css` + 12 UI Primitives) بتصميم مناسب لمجال مشروعك، مع دعم كامل للعربي والإنجليزي وحالات الشاشة الأربعة ومعايير أمان الموبايل والـ PWA.

### 9. 🚦 تنفيذ محكوم بالـ Sprints (بدون AI فالت)
- **المشكلة:** لما تسيب الـ AI يشتغل براحته بيهلوس من كتر الملفات في الـ Context، ويجري يعدّل حاجات من غير ما يرجعلك.
- **الحل مع AKF:** بيحمّل مواصفات خفيفة (`< 8 KB` — مكون واحد في كل مرة)، ويقف عند نقاط مراجعة إجبارية (`HARD STOP`)، وفي نهاية كل Sprint بيديك قايمة تحقق واضحة (`[A]/[B]/[C]/[D]/[E]`) قبل ما ينقل على اللي بعده.

---

## 📊 Vibe Coding vs. AKF Engine

| Dimension | Standard AI / Vibe Coding | 🏭 Architecture Knowledge Factory (AKF v4.3.1) |
| :--- | :--- | :--- |
| **Architecture** | Ad-hoc guesses; breaks under real traffic | **22 Production Components** + Custom `Slot 22+` synthesis |
| **Context Window** | Dumps massive docs → hallucinations | **Lazy-Loaded `< 8 KB` Digests** (1 component/turn) |
| **Existing Repos** | Surface-level code review | **Brownfield X-Ray** (`file:line` proof + Race Condition audit) |
| **Security** | Generic advice after the fact | **GATE 4 Pre-Release Audit** (`GO / NO-GO` + Cloudflare Adapter) |
| **Performance** | Works on 10 rows; crashes in prod | **GATE 5 Load & Query Gate** (`k6`/`JMeter` + `EXPLAIN ANALYZE`) |
| **Post-Launch Pivots** | Edits random files → stale comments & drift | **`akf_pivot_decision`** (Blast Radius + Repo-Wide Stale Sweep + Superseded Lock) |
| **PR Governance** | Architecture rots over time | **Local Fitness CI** (`.github/workflows/akf-fitness.yml`, 0 tokens) |
| **Verification** | "Trust me, it works" | **1,002+ `TC-*` Scenarios** + `Evidence-Based Done` |

> **Real-World Benchmark:** Tested cold on a popular open-source Node.js/Express boilerplate (`10k+` GitHub stars), AKF **Brownfield X-Ray** uncovered **44 verified production gaps** (`13 Critical`, `21 High`, `10 Medium`), and **GATE 5** caught **8 critical load & DB bottlenecks** (including a guaranteed MongoDB 32MB in-memory sort crash at 500k users and 2M-doc `COLLSCAN`) with runnable `k6` and `mongosh` scripts—all in read-only mode.

---

## 📦 Inside the 22-Component Production Registry (+ `Slot 22+`)

| Category | Production Components Included |
| :--- | :--- |
| **Core & Security** | `01` Identity & Auth · `02` Multi-Tenant IAM & RLS · `07` WORM Audit Trail (SHA-256 Hash-Chain) |
| **Commerce & Ops** | `03` Payment Gateway (Double-Entry Ledger) · `04` Orders & Bookings · `09` Catalog & Pricing · `10` Subscriptions & Billing |
| **Engagement & Media** | `05` Unified Notifications (3-Lane Queues) · `06` Media & Document Vault · `14` CRM & Loyalty · `15` Realtime Chat |
| **Data, Geo & Workflows** | `08` Analytics & CQRS Reporting · `11` Search & Facets · `12` Geo-Tracking & Dispatch · `13` Multi-Step DAG Workflows |
| **Platform & DevSecOps** | `16` Observability & Resilience · `17` CI/CD & Infra Blueprint (K8s, Docker, 4-Gate CI) |
| **AI-Native Systems** | `18` Multi-Provider LLM Gateway · `19` Hybrid RAG & Vector Search · `20` Bounded AI Agents & Tool Calling |
| **Client Surfaces** | `21` Anti-AI-Slop Frontend Design System · `22` Mobile & PWA Architecture |
| **Custom Domains** | **`Slot 22+` Dynamic Synthesis:** Builds custom domain subsystems on-the-fly inheriting RLS, Audit, and Observability |

---

## Prerequisites

You will need two values from your AKF invite email:
- **Server URL:** `https://akf-mcp-server.ahmedemad3.workers.dev`
- **API Token:** `akf_trial_...` (or `akf_pro_...`)

> **Important:** Always keep the `Bearer ` prefix (with a space) before your token in the `Authorization` header.

---

## Part 1: Client Setup

### 1. Cursor
Open **Cursor Settings → MCP → Add new global MCP server** (or edit `.cursor/mcp.json` / `~/.cursor/mcp.json`) and add:

```json
{
  "mcpServers": {
    "akf": {
      "url": "https://akf-mcp-server.ahmedemad3.workers.dev",
      "headers": {
        "Authorization": "Bearer YOUR_AKF_TOKEN"
      }
    }
  }
}
```
Save the file and restart Cursor (or click the refresh icon in **Settings → MCP**).

---

### 2. Antigravity
Open **MCP Servers → Manage MCP Servers → View raw config** (`mcp_config.json`) and add:

```json
{
  "mcpServers": {
    "akf": {
      "serverUrl": "https://akf-mcp-server.ahmedemad3.workers.dev",
      "headers": {
        "Authorization": "Bearer YOUR_AKF_TOKEN"
      }
    }
  }
}
```
Save the file and refresh your MCP servers list.

---

### 3. Claude (Desktop & Claude Code)

#### Option A: Claude Code (CLI)
Run this single command in your terminal:

```bash
claude mcp add --transport http akf https://akf-mcp-server.ahmedemad3.workers.dev --header "Authorization: Bearer YOUR_AKF_TOKEN"
```

#### Option B: Claude Desktop
Open `claude_desktop_config.json`:
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

Add the following block (requires Node.js installed):

```json
{
  "mcpServers": {
    "akf": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://akf-mcp-server.ahmedemad3.workers.dev",
        "--header",
        "Authorization: Bearer YOUR_AKF_TOKEN"
      ]
    }
  }
}
```
Save the file and fully quit & reopen Claude Desktop.

---

### 4. OpenAI Codex CLI
Open `~/.codex/config.toml` and add:

```toml
[mcp_servers.akf]
url = "https://akf-mcp-server.ahmedemad3.workers.dev"
http_headers = { Authorization = "Bearer YOUR_AKF_TOKEN" }
```
Save the file and start a new Codex session.

---

### 5. OpenCode
Open `opencode.json` in your project root (or `~/.config/opencode/opencode.json` globally) and add:

```json
{
  "mcp": {
    "akf": {
      "type": "remote",
      "url": "https://akf-mcp-server.ahmedemad3.workers.dev",
      "headers": {
        "Authorization": "Bearer YOUR_AKF_TOKEN"
      }
    }
  }
}
```
Save the file and restart OpenCode.

---

### Verify Your Connection
Open a new chat in your AI client and ask:
> `List the available AKF MCP tools and prompts.`

You should see **7 AKF tools** (`akf_start_selection`, `akf_get_discovery`, `akf_get_orchestrator`, `akf_get_blueprint_digest`, `akf_get_sprint_contracts`, `akf_verify_sprint`, `akf_pivot_decision`) and **3 built-in prompts** (`akf-new-project`, `akf-legacy-component`, `akf-xray-repo`).

---

## Part 2: Ready-to-Use Prompts (Copy-Paste for Every Mode & Gate)

You don't need to remember internal tool names. Copy any of these natural prompts (in **English** or **Arabic**) to trigger the exact AKF workflow:

### 1. 🟢 Start a New Project from Scratch (Gates 0 → 3)
- **English:**
  > `Use AKF to start a new project: [describe your SaaS / platform idea, stack, and key features]. Select the required components, propose any Slot 22+ custom subsystems, and stop at Hard Stop 0 for my confirmation.`
- **العربية:**
  > `استخدم AKF عشان نبدأ مشروع جديد: [اوصف فكرة المشروع والـ Stack وأهم المميزات]. اختار المكونات المطلوبة واقترح أي مكونات مخصصة (Slot 22+)، وقف عند Hard Stop 0 عشان أراجع وأوافق.`

*(Built-in MCP Prompt shortcut: `/akf-new-project`)*

---

### 2. 🔬 Audit an Existing Repository (Brownfield X-Ray)
- **English:**
  > `Use AKF to inspect this existing repository, identify all architectural and security gaps against production standards with file:line evidence, and generate a zero-breaking-change remediation plan without modifying my code yet.`
- **العربية:**
  > `استخدم AKF عشان تفحص الريبو الحالي ده، وتطلّع كل الفجوات المعمارية والأمنية مقارنة بمعايير الـ Production بأدلة file:line، وتعمل خطة إصلاح بدون كسر أي حاجة شغالة ومن غير ما تعدّل الكود دلوقتي.`

*(Built-in MCP Prompt shortcut: `/akf-xray-repo`)*

---

### 3. 🧩 Add a Single Module to an Existing Project
- **English:**
  > `Use AKF to integrate ONLY component [03 - Payment Gateway] into my existing codebase. Scan my current stack first, run Gate 1 discovery for this component, and stop for my approval before writing code.`
- **العربية:**
  > `استخدم AKF عشان تدمج المكون [03 - Payment Gateway] فقط جوه مشروعي الحالي. افحص الـ Stack الموجود الأول، وشغّل أسئلة Gate 1 للمكون ده، وقف لحد ما أوافق قبل ما تكتب أي كود.`

*(Built-in MCP Prompt shortcut: `/akf-legacy-component`)*

---

### 4. ⚙️ Execute & Verify a Sprint (Sprint Exit Gate)
- **English:**
  > `Start Sprint 1 for component 01. Load the AKF sprint contracts, implement strictly following 4-GUARDRAILS.md, and stop at the Sprint Verification Gate when done.`
- **العربية:**
  > `ابدأ Sprint 1 للمكون 01. حمّل عقود السبرينت من AKF، نفّذ الكود بالتزام كامل بـ 4-GUARDRAILS.md، وقف عند بوابة التحقق في نهاية السبرينت.`

> **When AKF stops at `HARD STOP — SPRINT X VERIFICATION`, reply with one letter (لما يقف عند بوابة نهاية السبرينت رد بحرف واحد):**
> - `[A]` — Run API & Headless integration tests (اختبارات الـ API والـ DB بدون متصفح)
> - `[B]` — Run Full Browser E2E tests (اختبارات E2E بمتصفح فعلي + فحص RTL/LTR)
> - `[C]` — Skip verification and start Sprint X+1 (تخطي والانتقال للسبرينت التالي)
> - `[D]` — Run **Security Diff Review** on this sprint's `git diff` (فحص أمني لتعديلات السبرينت)
> - `[E]` — Run **GATE 5 Performance & Query Audit** (فحص الأداء واستعلامات الداتابيز)

---

### 5. 🛡️ Pre-Release Security Audit (`GATE 4` — `GO / NO-GO`)
- **English:**
  > `This project is ready for release. Use AKF GATE 4 to run a comprehensive pre-release security audit, generate the Threat Model, check for critical/high vulnerabilities with file:line evidence, and give me a GO / NO-GO verdict.`
- **العربية:**
  > `المشروع جاهز للإطلاق. استخدم AKF GATE 4 عشان تعمل فحص أمني شامل قبل الـ Production، وتولّد الـ Threat Model، وتكشف الثغرات الحرجة والعالية بأدلة file:line، وتديني قرار نهائي GO أو NO-GO.`

---

### 6. ⚡ Pre-Production Performance & Query Audit (`GATE 5` — `GO / NO-GO`)
- **English:**
  > `Use AKF GATE 5 to audit this project's performance before production. Target baseline: 200 concurrent users (Peak RPS = 100), SLA: p95 < 250ms and Error Rate < 1%, expected data volumes: [e.g., users = 500,000, orders = 2,000,000]. Generate both GATE5-LOAD-TEST-REPORT.md and GATE5-DB-PERFORMANCE-REPORT.md without modifying code yet.`
- **العربية:**
  > `استخدم AKF GATE 5 عشان تفحص أداء المشروع ده قبل الـ Production. عايزين نقيس على 200 مستخدم متزامن (Peak RPS = 100)، بـ SLA: p95 < 250ms و Error Rate < 1%، وبحجم بيانات متوقع: [مثلاً: users = 500,000 و orders = 2,000,000]. طلّعلي تقرير الـ Load Testing وتقرير أداء الـ Database بدون ما تعدّل الكود دلوقتي.`

---

### 7. 🔄 Change a Locked Architectural / Business Decision (`akf_pivot_decision`)
- **English:**
  > `We need to change our locked decision in Component [01 - Auth]: instead of [current approach], we want to move to [target approach, e.g., Redis token revocation + OAuth2/SSO] with zero downtime and zero user kickout. Use AKF akf_pivot_decision to calculate the Blast Radius (including a repo-wide stale-reference sweep), write /doc/PIVOT-MIGRATION-PLAN.md, and stop for my approval before editing any code.`
- **العربية:**
  > `عايزين نغيّر قرارنا في المكون [01 - Auth]: بدل [الوضع الحالي]، عايزين نتحوّل لـ [الوضع المطلوب، مثلاً: Redis Token Revocation + OAuth2/SSO] بدون Downtime وبدون ما نطرد المستخدمين الحاليين. استخدم AKF akf_pivot_decision عشان تحسبلي الـ Blast Radius (بما فيها مسح الكومنتات والملفات القديمة في الريبو) وتكتب /doc/PIVOT-MIGRATION-PLAN.md وتقف لموافقتي قبل ما تعدّل أي كود.`

---

## Part 3: How the 7-Tool State Machine Works

```text
[STEP 1] akf_start_selection      ──▶ Select active components (01–22 + Slot 22+) OR route to Brownfield X-Ray
                │
                ▼
[STEP 2] akf_get_discovery        ──▶ GATE 1: Answer [A]/[B]/[C] trade-off questions (1 component/turn)
                │
                ▼
[STEP 3] akf_get_orchestrator     ──▶ GATE 2 & 3: Load Principal Architect rules, Sprint 0 Fitness CI, GATE 4 & GATE 5
                │
                ▼
[STEP 4] akf_get_blueprint_digest ──▶ GATE 2: Pull compact <8KB digests (Invariants, ADRs, Endpoints, TC-* IDs)
                │
                ▼
[STEP 5] akf_get_sprint_contracts ──▶ Sprint Execution: Pull full contracts, guardrails & verification specs
                │
                ▼
[STEP 6] akf_verify_sprint        ──▶ Sprint Exit Gate: [A] API/Headless | [B] Browser E2E | [C] Skip
                                                        [D] Security Diff (GATE 4) | [E] Performance (GATE 5) | "xray"
                │
                ▼
[STEP 7] akf_pivot_decision       ──▶ Post-Launch Pivot: Blast Radius + Stale-Reference Sweep + Superseded Lock + HARD STOP
```

---

## Best Practices
1. **Always start with `akf_start_selection`** (or a built-in prompt) so the AI loads the Gate State Machine.
2. **Respect the 1-component-per-call rule** on `akf_get_discovery`, `akf_get_blueprint_digest`, `akf_get_sprint_contracts`, `akf_verify_sprint`, and `akf_pivot_decision` to keep payloads `< 8 KB` and prevent hallucinations.
3. **Use the `files` filter during coding:** Pass `files: ["3-CONTRACTS.yaml", "4-GUARDRAILS.md"]` to `akf_get_sprint_contracts` when you only need contracts or guardrails.
4. **Use a fresh chat for GATE 4 / GATE 5 / X-Ray / Pivot:** Running audits or decision pivots in a clean session prevents context anchoring and yields sharper, evidence-backed findings.
5. **Refresh your MCP connection after AKF upgrades:** Reload your IDE's MCP server list so newly released tools (like `akf_pivot_decision`) appear immediately.

---

## Troubleshooting

| Error / Issue | Cause | Fix |
| :--- | :--- | :--- |
| **`401 Unauthorized`** | Missing, expired, or mistyped token. | Ensure the header is exactly `"Bearer akf_..."` with a space after `Bearer`, and confirm your license is active. |
| **`429 Daily trial quota reached`** | Daily quota for `trial_7d` keys has been reached. | Quota resets at **00:00 UTC**, or upgrade to a `monthly_30d` plan. |
| **`429 Rate limit exceeded`** | More than 25 requests in 1 minute. | Wait 60 seconds and retry. |
| **Invalid URL / Connection failed** | Missing `https://` or wrong JSON key (`url` vs `serverUrl`). | Confirm the exact key name for your client in Part 1 above. |
| **New tool (`akf_pivot_decision`) not visible** | IDE cached the older MCP tool schema. | Restart your IDE or click **Refresh** in MCP settings. |

---

## Support
For license renewals, team onboarding, or setup assistance, reply directly to your AKF invite email.
