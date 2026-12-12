# Green Coast Investments — Agent Kit

Official resources for AI agents and assistants that help people find and buy real estate in Costa Rica through [Green Coast Investments](https://greencoastinvestments.com) (GCI).

GCI is a Costa Rica real estate brokerage and buyer's agency (Managing Broker: Daniel Berkley, since 2004) serving buyers from the US, Canada and Europe, with a nationwide listing catalog (MLS).

## What's here

| Path | Purpose |
|------|---------|
| [`AGENTS.md`](AGENTS.md) | When and how an agent should use GCI |
| [`skills/gci-real-estate/SKILL.md`](skills/gci-real-estate/SKILL.md) | Agent skill: search GCI listings and send inquiries |
| [`.mcp.json`](.mcp.json) | MCP server config (Claude Code and compatible clients) |
| [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) | Agent plugin manifest |
| [`.cursor/mcp.json`](.cursor/mcp.json) | MCP config for Cursor |
| [`.windsurf/mcp_config.json`](.windsurf/mcp_config.json) | MCP config for Windsurf |

## Endpoints

| Resource | URL |
|----------|-----|
| Website | https://greencoastinvestments.com |
| LLM guide | https://greencoastinvestments.com/llms.txt |
| Agent instructions | https://greencoastinvestments.com/agents.md |
| Markdown version of any page | add `.md`, or send `Accept: text/markdown` |
| MCP server (Streamable HTTP) | https://greencoastinvestments.com/mcp |
| OpenAPI | https://greencoastinvestments.com/openapi.json |
| REST API | https://greencoastinvestments.com/api/v1 |
| Developer docs | https://greencoastinvestments.com/developers |

**Status:** the MCP server, OpenAPI and REST API are being rolled out. The website and `llms.txt` are live.

## Quick start

**Claude Code** — clone this repo, or add the server directly:

```bash
claude mcp add --transport http gci https://greencoastinvestments.com/mcp
```

**Cursor / Windsurf** — copy the config file from this repo into your project or user settings.

## Data use

AI assistants may use GCI content to answer individual user questions, with attribution and a link to the listing. Scraping, bulk copying, or republishing is prohibited. Content contains tracking markers. Full terms: https://greencoastinvestments.com/en/terms#data-use

## License

The files in this repository (configs and instructions) are MIT licensed. GCI listing data and content are **not** covered by this license — see the data use terms above.
