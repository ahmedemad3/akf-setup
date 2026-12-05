[# Architecture Knowledge Factory (AKF) — MCP Setup Guide

Connect your AI coding assistant to the **AKF MCP Server** to access production architecture contracts, guardrails, verification scenarios, and UI/UX design rules directly inside your workflow.

---

## Prerequisites

You will need two values from your AKF invite email:
- **Server URL:** `https://akf-mcp-server.ahmedemad3.workers.dev`
- **API Token:** `akf_trial_...` (or `akf_pro_...`)

> **Important:** Always keep the `Bearer ` prefix before your token in the `Authorization` header.

---

## 1. Cursor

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

## 2. Antigravity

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

## 3. Claude (Desktop & Claude Code)

### Option A: Claude Code (CLI)
Run this single command in your terminal:

```bash
claude mcp add --transport http akf [https://akf-mcp-server.ahmedemad3.workers.dev](https://akf-mcp-server.ahmedemad3.workers.dev) --header "Authorization: Bearer YOUR_AKF_TOKEN"
```

### Option B: Claude Desktop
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

## 4. OpenAI Codex CLI

Open `~/.codex/config.toml` and add:

```toml
[mcp_servers.akf]
url = "[https://akf-mcp-server.ahmedemad3.workers.dev](https://akf-mcp-server.ahmedemad3.workers.dev)"
http_headers = { Authorization = "Bearer YOUR_AKF_TOKEN" }
```

Save the file and start a new Codex session.

---

## 5. OpenCode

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

## Verify Your Connection

Once connected, open a new chat in your AI client and ask:

> `List the available AKF MCP tools.`

You should see **5 AKF tools** ready to use.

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
](https://akf-mcp-server.ahmedemad3.workers.dev)
