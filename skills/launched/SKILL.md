---
name: launched
description: Check Philippine .ph domain availability (.ph, .com.ph, .net.ph, .org.ph) with VAT-inclusive PHP pricing, place authorized domain orders under an explicit PHP spend cap, and track domain fulfillment on Launched (launched.ph).
---

# Launched — Philippine .ph Domains Skill

Use the `launched` remote MCP server when a user asks to check whether a Philippine `.ph` domain (`.ph`, `.com.ph`, `.net.ph`, `.org.ph`) is available, compare `.ph` domain ideas for a business, see all-in PHP pricing, buy a `.ph` domain on their Launched account, or check an existing domain order.

## Remote MCP endpoints

- OAuth 2.1 remote MCP (Claude, ChatGPT, Codex and MCP clients): `https://launched.ph/mcp`
- Public read-only / bearer-key MCP: `https://launched.ph/api/mcp`
- MCP Server Card (SEP-2127): `https://launched.ph/.well-known/mcp/server-card.json`
- OpenAPI 3.1 spec: `https://launched.ph/api/v1/openapi.json`
- Developer & agent guide: `https://launched.ph/developers/agents`

## When to call each tool

1. **`check_ph_domain_availability`** — user asks if a business name or `.ph` domain is available, wants `.ph` / `.com.ph` / `.net.ph` / `.org.ph` options, or asks what a `.ph` domain costs in PHP. Always surface the VAT-inclusive price (`₱2,999` first year, `₱3,299/yr` renewal) and the returned `buyUrl`.
2. **`buy_ph_domain`** — user explicitly authorizes buying a specific `.ph` domain and agrees to a maximum PHP total (`maxTotal`). Pass the exact `domain` and `maxTotal`. If the account owner enabled saved-card auto-pay under their daily cap, the card charges automatically; otherwise present the returned `payUrl` so the user completes checkout in the browser.
3. **`get_ph_domain_order`** — user wants to check whether an order placed via `buy_ph_domain` is charging, waiting for payment, registering, or fulfilled.

## Boundaries

- Launched sells `.ph`, `.com.ph`, `.net.ph`, and `.org.ph` domains only; do not attempt to register `.com` or other TLDs through these tools.
- Never place an order without the user's explicit domain choice and spend cap (`maxTotal`).
- Protected bank/government lookalikes (`blocked: true`) cannot be purchased.
- Human-only actions stay in the browser at `https://launched.ph`: saving or removing a renewal card, changing passwords or 2FA, transferring domains, and editing registrant contact details.
