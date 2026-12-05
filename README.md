# Architecture Knowledge Factory (AKF) — MCP Setup & Usage Guide

Connect your AI coding assistant to the **AKF MCP Server** to access production architecture contracts, guardrails, verification scenarios, and UI/UX design rules directly inside your workflow.

---

## Prerequisites

You will need two values from your AKF invite email:
- **Server URL:** `https://akf-mcp-server.ahmedemad3.workers.dev`
- **API Token:** `akf_trial_...` (or `akf_pro_...`)

> **Important:** Always keep the `Bearer ` prefix before your token in the `Authorization` header.

---

## Part 1: Client Setup

### 1. Cursor
Open **Cursor Settings → MCP → Add new global MCP server** (or edit `.cursor/mcp.json` in your project / `~/.cursor/mcp.json` globally) and add:

```json
{
  "mcpServers": {
    "akf": {
      "url": "[https://akf-mcp-server.ahmedemad3.workers.dev](https://akf-mcp-server.ahmedemad3.workers.dev)",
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
      "serverUrl": "[https://akf-mcp-server.ahmedemad3.workers.dev](https://akf-mcp-server.ahmedemad3.workers.dev)",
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
claude mcp add --transport http akf [https://akf-mcp-server.ahmedemad3.workers.dev](https://akf-mcp-server.ahmedemad3.workers.dev) --header "Authorization: Bearer YOUR_AKF_TOKEN"
```

#### Option B: Claude Desktop
Open your `claude_desktop_config.json`:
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
        "[https://akf-mcp-server.ahmedemad3.workers.dev](https://akf-mcp-server.ahmedemad3.workers.dev)",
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
url = "[https://akf-mcp-server.ahmedemad3.workers.dev](https://akf-mcp-server.ahmedemad3.workers.dev)"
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
      "url": "[https://akf-mcp-server.ahmedemad3.workers.dev](https://akf-mcp-server.ahmedemad3.workers.dev)",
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
> `List the available AKF MCP tools.`

You should see **5 AKF tools** ready to use.

---

## Part 2: How to Use AKF (The 5-Tool Workflow)

AKF is **not** a generic prompt library — it is a structured, **Gate-driven Architecture State Machine**. Instead of dumping massive documentation into your AI's context window, your AI assistant pulls only the exact knowledge needed at each stage of your project.

### Workflow Overview

```text
[STEP 1] akf_start_selection      ──▶ Select active components from the 21-component catalog
                │
                ▼
[STEP 2] akf_get_discovery        ──▶ Gate 1: Answer [A]/[B]/[C] architectural trade-off questions (1 component/turn)
                │
                ▼
[STEP 3] akf_get_orchestrator     ──▶ Gate 2 & 3: Load Principal Architect rules & unified /doc blueprint schema
                │
                ▼
[STEP 4] akf_get_blueprint_digest ──▶ Gate 2: Pull compact <8KB digests (ADRs, Invariants, Endpoints, TC-* IDs)
                │
                ▼
[STEP 5] akf_get_sprint_contracts ──▶ Sprint Execution: Pull full contracts, guardrails & verification files
```

---

### Tool-by-Tool Reference

#### 1. `akf_start_selection` — Project Kickoff & Component Selection
* **When to use:** Always call this **first** when starting a new project, analyzing a PRD, or refactoring a legacy system.
* **What it does:** Loads the Architecture Component Selector skill, the Autonomous Gate State Machine, the Slot 22+ policy (for custom domain components), and the 21-component catalog.
* **Parameters:**
  * `project_summary` *(optional string)*: Brief description of your project or domain.
* **Example Prompt:**
  > `Use AKF (akf_start_selection) to analyze my project and select the required architecture components: I am building a multi-tenant B2B SaaS invoicing platform with role-based access, Stripe billing, and an admin dashboard.`

---

#### 2. `akf_get_discovery` — Gate 1: Trade-off Discovery (1 Component per Turn)
* **When to use:** After components are selected, to lock in architectural decisions before writing any design docs or code.
* **What it does:** Fetches `1-DISCOVERY.md` containing structured architectural questions with `[A]/[B]/[C]` trade-off options for the active component.
* **Parameters:**
  * `component_ids` *(required array)*: Strictly **one** 2-digit component ID per turn (e.g., `["01"]`).
* **Strict Rule:** **Never** ask the AI to call this for multiple components in a single turn. Complete one component's discovery round, answer the `[A]/[B]/[C]` choices, then move to the next.
* **Example Prompt:**
  > `Run Gate 1 discovery for component 01 using akf_get_discovery and ask me the [A]/[B]/[C] trade-off questions.`

---

#### 3. `akf_get_orchestrator` — Gates 2 & 3: Blueprint Schema & Self-Audit Rules
* **When to use:** Once Gate 1 discovery is complete and you are ready to generate your system architecture blueprint (`/doc` artifacts).
* **What it does:** Loads the Principal Solution Architect Master Orchestrator rules, Slot 22+ policy, the unified `9+1 /doc` blueprint schema, and the Cross-Artifact Self-Audit checklist.
* **Parameters:** None (`{}`).
* **Example Prompt:**
  > `Load the AKF orchestrator rules (akf_get_orchestrator) so we can prepare the unified /doc architecture blueprint.`

---

#### 4. `akf_get_blueprint_digest` — Gate 2: Compact Architectural Digests
* **When to use:** Right after loading the orchestrator, to feed your AI the architectural invariants, ADRs, API endpoints, events, guardrails, and test case IDs (`TC-*`) for each selected component without blowing up the context window.
* **What it does:** Returns a compact (`<8KB`) architectural digest for a single component.
* **Parameters:**
  * `component_ids` *(required array)*: Strictly **one** 2-digit component ID per call (e.g., `["01"]`).
* **Strict Rule:** Do **not** batch multiple component IDs into one call. Let the AI fetch them one by one.
* **Example Prompt:**
  > `Fetch the blueprint digest for component 01 using akf_get_blueprint_digest and draft the corresponding section in our /doc blueprint.`

---

#### 5. `akf_get_sprint_contracts` — Sprint Execution: Full Implementation Specs
* **When to use:** During active coding/sprint execution, when you need the full, production-grade specs for a specific component.
* **What it does:** Fetches the full `2-ARCHITECTURE.md`, `3-CONTRACTS.yaml`, `4-GUARDRAILS.md`, and `5-VERIFICATION.md` files for a single component.
* **Parameters:**
  * `component_ids` *(required array)*: Strictly **one** 2-digit component ID per call (e.g., `["21"]`).
  * `files` *(optional array)*: Filter to fetch only the exact files you need right now (e.g., `["3-CONTRACTS.yaml", "4-GUARDRAILS.md"]`) to save tokens and keep the AI focused.
* **Example Prompts:**
  > *Full component:* `We are starting Sprint 1 for component 01. Call akf_get_sprint_contracts for ["01"] and implement the service strictly following the contracts and guardrails.`
  >
  > *Targeted files (Recommended):* `Call akf_get_sprint_contracts for component ["21"] with files ["3-CONTRACTS.yaml", "4-GUARDRAILS.md"] and build the SaaS dashboard layout.`

---

### Best Practices for Best Results
1. **Always start with `akf_start_selection`:** Skipping Step 1 causes the AI to miss the Gate State Machine and component IDs.
2. **One component per call:** Respect the 1-component-per-call rule on `akf_get_discovery`, `akf_get_blueprint_digest`, and `akf_get_sprint_contracts`. This keeps the AI sharp and prevents hitting rate limits or context truncation.
3. **Use the `files` filter during coding:** When you only need API schemas or UI rules, pass `files: ["3-CONTRACTS.yaml", "4-GUARDRAILS.md"]` to `akf_get_sprint_contracts`.
4. **Answer `[A]/[B]/[C]` explicitly:** During Gate 1 discovery, replying with clear choices (e.g., `1-A, 2-B, 3-A`) produces much cleaner, deterministic blueprints.

---

## Part 3: End-to-End Project Walkthrough (Real Example)

Below is a complete walkthrough showing how to take a real project—a **Multi-Tenant B2B Invoicing SaaS**—from an initial idea to production-ready code using all 5 AKF tools in order.

---

### Turn 1 — Kickoff & Component Selection (`akf_start_selection`)
**What you prompt:**
> `Use AKF to start a new project: a multi-tenant B2B invoicing SaaS with RBAC, Stripe subscriptions, PDF invoice generation, and a modern admin dashboard. Call akf_start_selection first.`

**What the AI does:**
* Calls `akf_start_selection(project_summary="Multi-tenant B2B invoicing SaaS...")`.
* Evaluates the 21-component catalog and proposes the active components for your project (for example: `01` Auth/Identity, `02` Multi-Tenancy, `06` Billing/Payments, `21` Frontend Design System).
* Asks you to confirm the selected component list before moving to Gate 1.

**Your reply:**
> `Confirmed. Proceed with components 01, 02, 06, and 21.`

---

### Turn 2 — Gate 1: Trade-off Discovery (`akf_get_discovery`)
**What you prompt:**
> `Start Gate 1 discovery for component 01.`

**What the AI does:**
* Calls `akf_get_discovery(component_ids=["01"])` *(strictly 1 component per turn)*.
* Presents the structured `[A]/[B]/[C]` architectural questions from `1-DISCOVERY.md` (e.g., Session vs. JWT, MFA policy, Tenant isolation strategy).

**Your reply:**
> `For component 01: 1-B, 2-A, 3-C. Now run Gate 1 discovery for component 02.`

*(Repeat this short loop for `02`, `06`, and `21` until all selected components are locked in.)*

---

### Turn 3 — Gate 2: Load Orchestrator & Blueprint Digests (`akf_get_orchestrator` + `akf_get_blueprint_digest`)
**What you prompt:**
> `All Gate 1 decisions are locked. Call akf_get_orchestrator, then fetch the blueprint digests one by one using akf_get_blueprint_digest and generate our unified /doc architecture blueprint.`

**What the AI does:**
1. Calls `akf_get_orchestrator()` to load the `9+1 /doc` schema and Self-Audit checklist.
2. Calls `akf_get_blueprint_digest(component_ids=["01"])`, then `["02"]`, `["06"]`, and `["21"]` individually.
3. Generates your `/doc` architecture files (System Architecture, ADRs, API Contracts, Security & Verification Matrix) and runs the Cross-Artifact Self-Audit.

---

### Turn 4 — Sprint Execution: Implement Backend (`akf_get_sprint_contracts`)
**What you prompt:**
> `Start Sprint 1 for component 01 (Auth & RBAC). Call akf_get_sprint_contracts for ["01"] and implement the backend endpoints, database schema, and tests strictly following the contracts and guardrails.`

**What the AI does:**
* Calls `akf_get_sprint_contracts(component_ids=["01"])`.
* Pulls the full `2-ARCHITECTURE.md`, `3-CONTRACTS.yaml`, `4-GUARDRAILS.md`, and `5-VERIFICATION.md`.
* Writes the implementation and verification tests (`TC-*`) matching the exact spec.

---

### Turn 5 — Sprint Execution: Targeted UI Build (`akf_get_sprint_contracts` with `files` filter)
**What you prompt:**
> `Start Sprint 2 for the Admin Dashboard UI. Call akf_get_sprint_contracts for ["21"] with files ["3-CONTRACTS.yaml", "4-GUARDRAILS.md"] and build the invoices table and dark-mode layout.`

**What the AI does:**
* Calls `akf_get_sprint_contracts(component_ids=["21"], files=["3-CONTRACTS.yaml", "4-GUARDRAILS.md"])`.
* Loads only the UI design contracts and guardrails (saving context tokens) and builds the dashboard strictly aligned with your design system.

---

## Troubleshooting

| Error / Issue | Cause | Fix |
| :--- | :--- | :--- |
| **`401 Unauthorized`** | Missing, expired, or mistyped token. | Ensure the header is exactly `"Bearer akf_..."` with a space after `Bearer`, and verify your license hasn't expired. |
| **`429 Daily trial quota reached`** | Daily quota for `trial_7d` keys has been reached. | Quota resets automatically at **00:00 UTC**, or upgrade to a `monthly_30d` plan. |
| **`429 Rate limit exceeded`** | More than 25 requests in 1 minute. | Wait 60 seconds and retry. |
| **Invalid URL / Connection failed** | Missing `https://` protocol or wrong key name (`url` vs `serverUrl`). | Confirm the URL starts with `https://` and matches the exact field name for your client above. |

---

## Support

If you need a license renewal or run into setup issues, reply directly to your AKF invite email.
