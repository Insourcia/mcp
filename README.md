# Insourcia MCP — Smithery Listing

This repo publishes the [Insourcia](https://insourcia.io) MCP server on the [Smithery](https://smithery.ai) catalog.

The server itself is hosted by Insourcia at `https://mcp.insourcia.io`. This repo only contains the Smithery listing metadata — no source code, no deployment.

## What it does

Insourcia is a French company intelligence platform. The MCP server exposes structured access to:

- `search_companies` — search companies by name, SIREN/SIRET, sector, location
- `get_company` — full company profile (identity, status, contact, structure)
- `get_financials` — historical financial statements
- `get_directors` — current and past directors / beneficial owners
- `search_announcements` — BODACC legal announcements

## Authentication

Two modes supported:

**OAuth (recommended for claude.ai / web clients)** — discovery via `/.well-known/oauth-authorization-server`. No config needed; sign in with your Insourcia account.

**API key (Claude Desktop, ChatGPT, scripts)** — pass an `isk_…` key in the Smithery config. Create one at <https://app.insourcia.io/settings/api-keys>.

## Transport

Streamable HTTP (MCP spec 2025-03). Endpoint: `https://mcp.insourcia.io/mcp`.

## Links

- Server: <https://mcp.insourcia.io>
- App: <https://app.insourcia.io>
- Docs: <https://app.insourcia.io/docs/mcp>
