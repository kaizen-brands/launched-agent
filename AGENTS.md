# Launched agent plugin

This repository packages the remote MCP connection for agent clients.
Start with [README.md](README.md) for installation and connection examples.
The [skill](skills/launched/SKILL.md) explains tool selection and inputs.

## Package layout

- `plugin.json` defines the base plugin identity.
- `.claude-plugin/` contains Claude packaging and the marketplace entry.
- `.cursor-plugin/` contains the Cursor manifest.
- `gemini-extension.json` configures Gemini.
- `server.json` describes the remote server.
- `glama.json` declares directory maintainers.

## Tool behavior

- Use the OAuth endpoint at launched.ph/mcp in client manifests.
- The separate /api/mcp endpoint supports public lookups and bearer access.
- Keep availability checks separate from purchases.
- A purchase requires the exact domain and an authorized PHP maximum.
- Use the order tool to look up an existing purchase.
- Never place a real order to check a documentation change.

## Verification

Read the [manifest checks](.github/workflows/ci.yml) before changing release metadata.
Keep the name and version consistent across clients.
Check both hidden and visible MCP connection files when a route changes.
Validate JSON using the Node assertions in the workflow.
Confirm the packaged skill and icon exist in a clean checkout.
