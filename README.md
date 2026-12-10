# LLM API Prices — MCP server

Read-only MCP over HTTP for live LLM API prices: 485 official models plus relay offers, cost estimates and price changes.

- Endpoint: `https://llmapiprice.com/mcp`
- Transport: Streamable HTTP, no auth, no API key
- Site: https://llmapiprice.com

## Tools

| Tool | What it returns |
|---|---|
| `search_models` | Official models by name/provider/capability/context/price |
| `get_model_offers` | Official price + up to 10 trusted relay offers, savings vs list |
| `get_best_by_job` | Rankings for coding-agents, cheap-chat, vision, reasoning, long-context, free |
| `estimate_cost` | Monthly USD estimate from tokens/request, requests/day, cache hits |
| `get_price_changes` | Recent official input/output price changes |
| `submit_feedback` | Report a wrong price or missing model (rate limited) |

Every row carries `source_url` and `checked_at`. Relay prices are self-reported; risky/pooled offers are excluded from recommendations.

## Client setup

Claude Code:

```bash
claude mcp add --transport http llm-api-prices https://llmapiprice.com/mcp
```

Cursor / generic JSON:

```json
{
  "mcpServers": {
    "llm-api-prices": { "url": "https://llmapiprice.com/mcp" }
  }
}
```

Example call:

```bash
curl -s https://llmapiprice.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_model_offers","arguments":{"model_key":"deepseek-v4.1-flash-1017"}}}'
```

## Data terms

Site data is free for non-commercial use with a visible link back and the retrieval date; commercial use needs written permission. See https://llmapiprice.com/api#licence.
