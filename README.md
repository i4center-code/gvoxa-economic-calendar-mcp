<p align="center">
  <a href="https://mcp.gvoxa.com">
    <img src="assets/gvoxa-logo.svg" alt="Gvoxa Economic Calendar Logo" width="110" height="110" />
  </a>
</p>

<h1 align="center">Gvoxa Economic Calendar MCP</h1>

<p align="center">
  <strong>Real-time Macroeconomic Calendar, Live Actuals &amp; Pre-Trade Event Risk MCP Server for AI Trading Agents</strong>
</p>

<p align="center">
  <a href="https://mcp.gvoxa.com"><img src="https://img.shields.io/badge/Endpoint-mcp.gvoxa.com%2Fmcp-10b981?style=flat-square" alt="Live Endpoint" /></a>
  <a href="https://mcp.gvoxa.com/pro"><img src="https://img.shields.io/badge/Gvoxa%20Pro-%2412%2Fmo%20%7C%20%2499%2Fyr-0ea5e9?style=flat-square" alt="Gvoxa Pro" /></a>
  <img src="https://img.shields.io/badge/Transport-Streamable%20HTTP-6366f1?style=flat-square" alt="Streamable HTTP" />
  <img src="https://img.shields.io/badge/Runtime-Cloudflare%20Edge-f97316?style=flat-square" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/License-MIT-slate?style=flat-square" alt="MIT License" />
  <a href="https://www.tensorblock.co/mcp/servers/github-i4center-code-gvoxa-economic-calendar-mcp-a0c5272f"><img src="https://mcp-index.tensorblock.co/v1/servers/github-i4center-code-gvoxa-economic-calendar-mcp-a0c5272f/badge.svg" alt="Indexed on TensorBlock MCP Index" /></a>
</p>

---

**Gvoxa Economic Calendar MCP** connects **ChatGPT, Claude, Grok, Cursor, Windsurf, VS Code, Gemini CLI**, and custom AI trading agents directly to live macroeconomic event data across **Forex, Gold & Precious Metals (`XAUUSD`, `XAGUSD`), Energy (`WTI`/`USOIL`, `Brent`, Natural Gas), and Crypto (`BTC`, `ETH`)**.

Built for **Forex & Gold traders, prop firm traders (FTMO / news-trading rule compliance), quantitative & algorithmic traders, financial analysts, trading websites, and signal channels** — hosted globally on Cloudflare Workers with zero local setup required.

---

## Why Traders & Analysts Use Gvoxa MCP

- **Zero Installation:** Remote Streamable HTTP endpoint at `https://mcp.gvoxa.com/mcp` — connect in seconds without running local Node or Python servers.
- **Pre-Trade News Risk Guard (`check_pre_trade_risk`):** Ask your AI assistant *"Is it safe to trade XAUUSD or EURUSD in the next 4 hours?"* and get an instant risk rating (`LOW`, `MEDIUM`, `HIGH`, `EXTREME`), countdown to the nearest high-impact release, and a clear pre-trade warning.
- **Live Actuals, Revisions & Surprise Deltas (Pro):** Track real-time CPI, NFP, FOMC, GDP, PMI, EIA Crude Oil Inventories, and central bank rate decisions with automatic actual-vs-forecast surprise calculation.
- **4 Asset Classes in One Server:** Cover `forex`, `metals`, `energy`, and `crypto` from a single unified MCP connection.
- **Read-Only & Safe:** All 4 tools are strictly read-only (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`).

---

## Quick Install

### One-Click Install

- [![Install in Cursor](https://img.shields.io/badge/Install%20in-Cursor-000000?style=for-the-badge)](https://cursor.com/en/install-mcp?name=gvoxa-economic-calendar&config=eyJ1cmwiOiJodHRwczovL21jcC5ndm94YS5jb20vbWNwIn0%3D)
- [![Install in VS Code](https://img.shields.io/badge/Install%20in-VS%20Code-007ACC?style=for-the-badge)](https://insiders.vscode.dev/redirect/mcp/install?name=gvoxa-economic-calendar&config=%7B%22name%22%3A%22gvoxa-economic-calendar%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.gvoxa.com%2Fmcp%22%7D)

### Remote MCP Endpoint

```text
https://mcp.gvoxa.com/mcp
```

### Cursor / Windsurf / Claude Desktop / Claude Code / Gemini CLI

Add this to your MCP configuration file (`~/.cursor/mcp.json`, `claude_desktop_config.json`, or `.mcp.json`):

```json
{
  "mcpServers": {
    "gvoxa-economic-calendar": {
      "url": "https://mcp.gvoxa.com/mcp",
      "headers": {
        "X-API-Key": "YOUR_GVOXA_PRO_API_KEY"
      }
    }
  }
}
```

> **Trying the Free Tier?** Simply omit the `headers` block — no API key or signup required to start testing Forex calendar events immediately.

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "gvoxa-economic-calendar": {
      "type": "http",
      "url": "https://mcp.gvoxa.com/mcp",
      "headers": {
        "X-API-Key": "${input:gvoxaApiKey}"
      }
    }
  },
  "inputs": [
    {
      "id": "gvoxaApiKey",
      "type": "promptString",
      "description": "Gvoxa Pro API Key (optional for Free tier)",
      "password": true
    }
  ]
}
```

### ChatGPT, Claude Web & Grok

Add a custom remote MCP connector pointing to:
- **Server URL:** `https://mcp.gvoxa.com/mcp`
- **Authentication Header (Pro):** `X-API-Key: gvx_pro_...` (or `Authorization: Bearer gvx_pro_...`)

---

## Available Tools (4 Read-Only Tools)

| Tool | Purpose | Key Parameters |
| --- | --- | --- |
| `get_economic_calendar` | Query scheduled macroeconomic events with currency, impact, UTC release time, forecast, previous, and (Pro) live actuals, revisions & surprise delta. | `date`, `from`, `to`, `currency`, `category` (`forex` \| `metals` \| `energy` \| `crypto` \| `all`), `impact` (`high` \| `medium` \| `low` \| `holiday` \| `all`), `limit` (1-200) |
| `get_high_impact_events` | Return only high-impact ("red folder") market-moving releases for fast daily prep. | `date`, `from`, `to`, `currency`, `category`, `limit` |
| `get_event_details` | Deep-dive into a single release by `event_id` or title `query` (e.g., `CPI`, `NFP`, `Unemployment Claims`) with surprise analysis and bilingual market interpretation (Pro). | `event_id`, `query`, `currency`, `date`, `category` |
| `check_pre_trade_risk` | Pre-trade news filter for any symbol or currency (`EURUSD`, `GBPUSD`, `USDJPY`, `XAUUSD`, `USOIL`, `BTCUSD`, etc.). Returns `LOW` / `MEDIUM` / `HIGH` / `EXTREME` risk, countdown, and warning. | `instrument` (required), `hours_ahead` (1-72, default `4`) |

---

## Example Prompts for Traders & Analysts

- *"Check pre-trade event risk for `XAUUSD` over the next 6 hours before I open a position."*
- *"Show all high-impact USD and EUR economic events scheduled for this week."*
- *"What was the actual US CPI release versus forecast today, and how big was the surprise?"*
- *"List upcoming energy inventory releases (`energy` category) that could move WTI Crude Oil this week."*
- *"Give me a morning macro briefing for `EURUSD`, `GBPUSD`, and `BTCUSD`."*

### Sample Output (`check_pre_trade_risk`)

```json
{
  "instrument": "XAUUSD",
  "hours_ahead": 4,
  "risk_level": "HIGH",
  "nearest_event": {
    "title": "Core CPI m/m",
    "currency": "USD",
    "impact": "high",
    "datetime_utc": "2027-01-13T13:30:00Z",
    "minutes_until": 42
  },
  "counts": { "high": 2, "medium": 1, "low": 0 },
  "warning": "High-impact USD inflation release in 42 minutes. Expect elevated XAUUSD spread and volatility."
}
```

---

## Free vs. Gvoxa Pro

| Feature | Free Tier | Gvoxa Pro ([Upgrade](https://mcp.gvoxa.com/pro)) |
| --- | --- | --- |
| **Price** | **$0** (no signup required) | **$12 / month** or **$99 / year** *(save 31%)* |
| **Request Quota** | 3 calls / UTC week | **Unlimited** |
| **Asset Classes** | Forex only | **All 4:** Forex, Gold/Metals, Energy & Crypto |
| **Forecast & Previous Values** | Included | Included |
| **Live Actuals, Revisions & Surprise Delta** | — | **Included** |
| **Bilingual Event Context & Market Analysis** | — | **Included** |
| **Pre-Trade Risk (`check_pre_trade_risk`)** | Forex pairs & currencies | **All instruments** (`XAUUSD`, `USOIL`, `BTCUSD`, Forex) |
| **Checkout & Instant API Key** | — | Instant **USDT / USDC** crypto checkout (TRC-20, BEP-20, Polygon, Arbitrum, Optimism, Base, ERC-20) |

Get your Pro API key instantly at **[https://mcp.gvoxa.com/pro](https://mcp.gvoxa.com/pro)**.

---

## Links & Support

- **Server Home & Live Preview:** [https://mcp.gvoxa.com](https://mcp.gvoxa.com)
- **Upgrade to Gvoxa Pro:** [https://mcp.gvoxa.com/pro](https://mcp.gvoxa.com/pro)
- **Gvoxa Platform:** [https://gvoxa.com](https://gvoxa.com)
- **Health Endpoint:** [https://mcp.gvoxa.com/health](https://mcp.gvoxa.com/health)
- **Privacy Policy:** [https://mcp.gvoxa.com/privacy](https://mcp.gvoxa.com/privacy)
- **Terms of Service:** [https://mcp.gvoxa.com/terms](https://mcp.gvoxa.com/terms)

---

## License

MIT License — see [LICENSE](LICENSE) for details.
