# CountySignals MCP server

CountySignals is a public-records lead feed for insurance agencies and local B2B sellers: it reads official state, city and federal filings every day (WA L&I, WSLCB, Oregon CCB, Texas TDLR and TABC, NYC DCWP, NY SLA, City of Chicago, FMCSA) and turns them into sales triggers such as new contractor licenses, general liability X-dates and restaurants that filed to open.

This is the public documentation of CountySignals' remote MCP server. The server code is not in this repository.

- **Endpoint:** `https://countysignals.com/mcp` (streamable HTTP, JSON responses)
- **Server card:** https://countysignals.com/.well-known/mcp/server-card.json
- **Registry:** [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.countysignals) as `com.countysignals/countysignals` · [Glama](https://glama.ai/mcp/connectors/com.countysignals/countysignals)

## Tools

All tools only read (`readOnlyHint: true`).

**Free, no token:**

| Tool | What it returns |
|---|---|
| `get_county_pulse` | For one launch county: businesses with a new license, pre-opening filing, insurance switch or status change in the last 7 days, GL policies on file expiring in the next 60 days (WA and OR), top trades and 5 recent records (names and places only) |
| `lookup_contractor_license` | A Washington contractor's license status, type and dates, plus the general liability carrier, policy expiration (X-date) and insurance agency on file, from WA L&I records |
| `search_preopening_counts` | How many restaurants and bars filed a liquor or food license application in the last 90 days in a WA, TX, NY or Chicago city or ZIP, with up to 25 names, places and dates |

**With a CountySignals API token** (Pro plan, `Authorization: Bearer cs_live_…` from Integrations & API): `search_leads`, `get_lead`, `list_events`, `territory_stats` (contacts with TCPA line type, the full feed and the nationwide FMCSA trucking pack, which excludes California and Vermont).

## Install

**Claude Code** (free tools):

```bash
claude mcp add --transport http countysignals https://countysignals.com/mcp
# with a token:
claude mcp add --transport http countysignals https://countysignals.com/mcp --header "Authorization: Bearer cs_live_..."
```

**Claude (claude.ai, Desktop):** Settings → Connectors → *Add custom connector* with `https://countysignals.com/mcp` (no sign-in for the free tools).

**ChatGPT (developer mode / connectors):** Settings → Connectors → Create → MCP server URL `https://countysignals.com/mcp`, no authentication for the free tools.

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "countysignals": { "url": "https://countysignals.com/mcp" }
  }
}
```

## Links

- Website: https://countysignals.com · For AI assistants: https://countysignals.com/ai-info · Method: https://countysignals.com/methodology
- Privacy: https://countysignals.com/legal/privacy · Support: info@countysignals.com · Opt-out: https://countysignals.com/opt-out
- Built by [Pablo Bravo](https://pablobravo44.dev/)
