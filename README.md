# Insourcia MCP

Public metadata for the **Insourcia** MCP server. The server itself is hosted by
Insourcia - this repository holds no source code and no deployment.

**French private-company intelligence**: search companies by name or SIREN/SIRET,
financial statements, directors and beneficial owners, ownership graphs, M&A and
insolvency events, watchlists and saved searches.

## Connect

| | |
|---|---|
| Endpoint | `https://mcp.insourcia.io/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 + PKCE, with dynamic client registration |
| Account | required - the free plan is enough to connect |

**Setup instructions for every supported client live at
<https://insourcia.io/docs/guides/mcp>.** That page is the single source of truth;
this README deliberately does not duplicate it.

## Where this server is listed

- Official MCP Registry - `io.insourcia/insourcia`
- Smithery - <https://smithery.ai/server/insourcia/insourcia>

## Tool surface

Deliberately not listed here. A copied list goes stale without anyone noticing -
this repository advertised 5 tools for three months while the server served 18.
Read it from the server instead, which needs no authentication:

```bash
curl -s -X POST https://mcp.insourcia.io/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Links

- Docs: <https://insourcia.io/docs/guides/mcp>
- App: <https://app.insourcia.io> (API keys under Settings > API)
- Privacy policy: <https://insourcia.io/confidentialite>
