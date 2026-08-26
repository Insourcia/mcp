# Insourcia MCP - Smithery Listing

This repo publishes the [Insourcia](https://insourcia.io) MCP server on the [Smithery](https://smithery.ai) catalog.

The server itself is hosted by Insourcia at `https://mcp.insourcia.io`. This repo only contains the Smithery listing metadata - no source code, no deployment.

## What it does

Insourcia is a French company intelligence platform: financials, directors, and M&A events for private (non-listed) French companies. The MCP server exposes 18 tools.

### Company data

- `search_companies` - search companies by name, SIREN/SIRET, sector, location, financial criteria
- `resolve_companies` - resolve a batch of company names to SIREN
- `get_company` - full company profile (identity, status, contact, structure)
- `get_financials` - historical financial statements
- `get_credit_risk` - credit risk score (Pro plan)
- `get_company_graph` - ownership and subsidiary graph

### Directors

- `get_directors` - current and past directors / beneficial owners
- `search_directors` - search directors by name, age, nationality
- `search_director_companies` - all companies tied to a given director

### Events and news

- `search_events` - search corporate events across companies (M&A, insolvency proceedings, BODACC)
- `get_events` - events for a single company
- `get_news` - personalised news feed
- `mark_news_read` - mark news items as read

### Watchlists and saved searches

- `watch_company` / `unwatch_company` - add or remove a company from your watchlist
- `list_watched_companies` - list watched companies
- `create_saved_search` - save a search as a monitored query
- `list_saved_searches` - list saved searches

All read tools are annotated `readOnlyHint: true`. `unwatch_company` is the only tool annotated `destructiveHint: true`.

## Authentication

An Insourcia account is required. Two modes are supported:

**OAuth (recommended for claude.ai and web clients)** - discovery via `/.well-known/oauth-authorization-server`, with dynamic client registration. No config needed; sign in with your Insourcia account.

**API key (Claude Desktop, ChatGPT, scripts)** - pass an `isk_…` key in the Smithery config. Create one at <https://app.insourcia.io/settings/api>.

The Free plan can connect and use most tools, under lower rate limits. `get_credit_risk` and result pagination require the Pro plan.

## Transport

Streamable HTTP. Endpoint: `https://mcp.insourcia.io/mcp`.

## Links

- Server: <https://mcp.insourcia.io>
- App: <https://app.insourcia.io>
- Docs: <https://insourcia.io/docs/guides/mcp>
- Privacy policy: <https://insourcia.io/confidentialite>
