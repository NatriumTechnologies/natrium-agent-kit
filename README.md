# Natrium Agent Kit

[![mcptry](https://mcptry.com/badge/sh.natrium/docs-mcp)](https://mcptry.com/servers/sh.natrium/docs-mcp)

Official AI agent rules (`AGENTS.md`), Agent Plugin manifest (`plugin.json`), Model Context Protocol config (`mcp.json`), and installable Agent Skills (`skills/*/SKILL.md`) for **[Natrium Encrypted Email](https://natrium.sh)**.

## Quick Install

### Agent Skills
```bash
npx skills add NatriumTechnologies/natrium-agent-kit
```

### Official npm SDK & CLI
```bash
npm install natrium-sdk
npx natrium-cli health
```

### MCP Servers (Streamable HTTP)
- **Public Docs MCP (no auth required):** `https://natrium.sh/api/docs/mcp` ([Official MCP Registry: `sh.natrium/docs-mcp`](https://registry.modelcontextprotocol.io/v0.1/servers/sh.natrium%2Fdocs-mcp/versions/latest))
- **Mail MCP (OAuth 2.0 / scoped API key):** `https://natrium.sh/api/mcp` ([Official MCP Registry: `sh.natrium/mcp`](https://registry.modelcontextprotocol.io/v0.1/servers/sh.natrium%2Fmcp/versions/latest))

## Contents
- `AGENTS.md` — Agent architecture guidance, capability routing, and API rules
- `.cursorrules` — IDE coding-agent rules for integrating with `natrium.sh`
- `plugin.json` — Agent Plugins v1.0.0 manifest (`https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`)
- `mcp.json` — Portable Streamable HTTP MCP server definitions
- `skills/natrium-docs/SKILL.md` — Query documentation, specs, and pricing without authentication
- `skills/natrium-sandbox/SKILL.md` — Test email workflows safely via the zero-auth Sandbox & async job polling
- `skills/natrium-mail/SKILL.md` — Operate encrypted mailboxes with OAuth 2.0 / scoped keys

## Official Links
- Website: https://natrium.sh
- Developer Portal: https://natrium.sh/developers
- API Docs: https://natrium.sh/docs
- MCP Server Docs: https://natrium.sh/docs/mcp
- Zero-Auth Sandbox: https://natrium.sh/sandbox
- OpenAPI 3.1 Spec: https://natrium.sh/openapi.json
- LLMs Summary: https://natrium.sh/llms.txt
