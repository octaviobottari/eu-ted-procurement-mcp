# EU TED Public Procurement & Tender Alerts MCP Server

[![AgentGrid EU TED Procurement MCP connector](https://glama.ai/mcp/connectors/actor.apify.agentgrid--eu-ted-procurement-mcp/eu-ted-public-procurement-and-tender-monitor-mcp-api/badges/score.svg)](https://glama.ai/mcp/connectors/actor.apify.agentgrid--eu-ted-procurement-mcp/eu-ted-public-procurement-and-tender-monitor-mcp-api)

Hosted, zero-browser, read-only **Model Context Protocol (MCP)** server backed by the official **European Union TED v3 API** (`api.ted.europa.eu/v3/notices/search`) with zero-duplicate incremental diffing (`diff_new_tenders`) and deadline-urgency Slack/Markdown digests.

- **Apify Store Listing:** [https://apify.com/agentgrid/eu-ted-procurement-mcp](https://apify.com/agentgrid/eu-ted-procurement-mcp)
- **Hosted Endpoint:** `https://agentgrid--eu-ted-procurement-mcp.apify.actor/mcp`
- **Free n8n Workflow Included:** [`n8n-template.json`](./n8n-template.json)

---

## Connect in 30 Seconds

### Claude Desktop / Cursor (`mcp.json`)
```json
{
  "mcpServers": {
    "eu-ted-procurement": {
      "url": "https://agentgrid--eu-ted-procurement-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### n8n / HTTP (`POST /mcp`)
Import [`n8n-template.json`](./n8n-template.json) or call the endpoint directly:
```bash
curl -X POST "https://agentgrid--eu-ted-procurement-mcp.apify.actor/mcp" \
  -H "Authorization: Bearer <YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"diff_new_tenders","arguments":{"cpvCode":"72000000","countryIso3":"ESP","limit":10,"seenNoticeIds":[]}}}'
```

---

## Available MCP Tools & Pricing

Pure Pay-Per-Event pricing on Apify Store (`$0.00` on invalid filters or upstream errors; Bronze 10% / Silver 20% / Gold 30% volume discounts):

| Tool | Description | Price / 1,000 |
| :--- | :--- | :---: |
| `search_ted_tenders` | Search official TED v3 notices by CPV code, ISO3 country, keyword, and date | **$5.00** |
| `get_tender_summary` | Compact notice breakdown with deadlines, buyer, CPVs, and PDF/XML links | **$4.00** |
| `diff_new_tenders` | Incremental monitor returning only unseen notices not in `seenNoticeIds` | **$6.00** |
| `export_tender_digest` | Pre-formatted Markdown or Slack `mrkdwn` digest sorted by deadline urgency | **$5.00** |

---

> **Note:** This repository provides the public MCP configuration, Smithery/Glama metadata, and free n8n workflow template pointing to the hosted `agentgrid` server on Apify Store. Proprietary server source code is not included here.

## License
MIT
