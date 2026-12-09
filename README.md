# Launched — Philippine .ph Domains Plugin & MCP Server

Official remote MCP server, Claude Code plugin, Agent Plugin, Cursor plugin, and `SKILL.md` for [Launched](https://launched.ph) (`launched.ph`).

## Connect in Claude, ChatGPT, Codex or MCP clients

- **Remote MCP URL (OAuth 2.1 + PKCE):** `https://launched.ph/mcp`
- **Public read-only / bearer-key MCP URL:** `https://launched.ph/api/mcp`
- **Claude Code:**
  ```bash
  claude mcp add --transport http launched https://launched.ph/mcp
  ```
- **Agent & developer documentation:** https://launched.ph/developers/agents
- **MCP Server Card (SEP-2127):** https://launched.ph/.well-known/mcp/server-card.json
- **OpenAPI 3.1 spec:** https://launched.ph/api/v1/openapi.json

## Tools

| Tool | Auth | Purpose |
| --- | --- | --- |
| `check_ph_domain_availability` | Public (or OAuth) | Check `.ph`, `.com.ph`, `.net.ph`, `.org.ph` availability and VAT-inclusive PHP pricing (`₱2,999` first year, `₱3,299/yr` renewal). |
| `buy_ph_domain` | OAuth / Agent key | Place an order under an explicit `maxTotal` PHP cap (saved-card auto-pay when enabled, or returns a `payUrl`). |
| `get_ph_domain_order` | OAuth / Agent key | Check status, total, and payment link of an order placed on the account. |

## License

MIT

## Install as a Claude Code plugin

```text
/plugin install launched --marketplace kaizen-brands/launched-agent
```
