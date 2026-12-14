# Green Coast Investments — Agent Kit

Official agent kit for **Green Coast Investments**, a real estate brokerage in Costa Rica. It connects AI agents (Claude, Cursor, Windsurf and any MCP client) to GCI's live property listings through a public, read-only MCP server and REST API.

- **MCP server (Streamable HTTP):** `https://greencoastinvestments.com/mcp`
- **REST API (OpenAPI 3.1):** `https://greencoastinvestments.com/openapi.json`
- **Developer docs:** https://greencoastinvestments.com/developers
- **No API key required.** Anonymous, rate-limited, read-only. Respect `RateLimit-*` and `Retry-After` headers.

## Quick start

### Claude Code

```bash
claude mcp add --transport http gci https://greencoastinvestments.com/mcp
```

### Cursor / Windsurf

Ready-made configs are in [`.cursor/mcp.json`](.cursor/mcp.json) and [`.windsurf/mcp_config.json`](.windsurf/mcp_config.json).

### Any MCP client

Point it at `https://greencoastinvestments.com/mcp` (Streamable HTTP). See [`.mcp.json`](.mcp.json).

## What's in this repo

| Path | Purpose |
|------|---------|
| `AGENTS.md` | When and how an agent should use GCI |
| `skills/gci-real-estate/SKILL.md` | Agent skill for searching Costa Rica listings |
| `.claude-plugin/plugin.json` | Claude plugin manifest |
| `.mcp.json`, `.cursor/`, `.windsurf/` | MCP client configs |
| `server.json` | MCP Registry entry |

## Tools

`search_properties`, `get_property`, `list_locations`, `submit_inquiry`, `get_company_info`. Full reference: https://greencoastinvestments.com/developers

## Terms

Use of the data is subject to the [API terms](https://greencoastinvestments.com/api-terms). Inquiries must be sent only with the end user's explicit consent.

## License

MIT
