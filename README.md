# Trademark Preflight — MCP Server

[![MCP Index](https://boternity.com/mcp-index/badge.svg?name=com.trademarkpreflight%2Fapi)](https://boternity.com/mcp-index/server?name=com.trademarkpreflight%2Fapi)

Trademark search and screening against the real USPTO register — 14.5M registered + pending US marks back to 1884, not SERP or directory approximations. Deterministic engine: conflict-density verdict (HIGH / MODERATE / LOW / CLEAR), exact + phonetic matches, Nice-class overlap, owners, serials, live/dead status, name alternatives.

## Connect (MCP · Streamable HTTP · no signup)

```sh
claude mcp add --transport http trademark-preflight https://api.trademarkpreflight.com/mcp
```

Endpoint: `https://api.trademarkpreflight.com/mcp` (JSON-RPC 2.0 over HTTP, protocol 2025-06-18)

## Tools

| Tool | Input | Free MCP output |
|---|---|---|
| `trademark_clearance` | ONE candidate name (+ optional Nice-class filter) | conflict-density card + counts (truncated) |
| `trademark_batch_clearance` | 2–10 distinct candidate names in one pass | per-name density + counts (truncated) |
| `trademark_status` | ONE USPTO serial number | status card (status_code, dates, dead) |

Full details of every input (syntax, constraints, interactions, defaults) are served live via `tools/list`.

## Pricing (full reports)

- **$0.05 per call** ($0.035/name in a 2–10 name batch, ONE USDC-on-Base settlement)
- **x402 rail**: unpaid request receives the 402 challenge carrying the authoritative price; one payment returns the full report
- No account, no API key. Malformed input is rejected before any payment is requested.
- MCP verdict cards are free; the web checker at https://trademarkpreflight.com is free-truncated.

## Not legal advice

Deterministic screening heuristic — conservative, not an attorney clearance opinion. Verify final decisions with qualified counsel.

## Scope of this repository

Documentation and connection configuration only. The screening engine, USPTO corpus crawler, and infrastructure are closed-source and served at the endpoint above. This server is also listed in the official MCP Registry as `com.trademarkpreflight/api` and on Glama.
