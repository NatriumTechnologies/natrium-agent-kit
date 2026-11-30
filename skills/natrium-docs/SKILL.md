---
name: natrium-docs
description: Search Natrium Encrypted Email API docs, architecture specs, pricing tiers, and OpenAPI schemas without authentication using Docs MCP, NLWeb /ask, Search for Agents, natrium-sdk, or natrium-cli.
---

# Query Natrium Documentation & Specifications

Use this skill whenever the user asks how Natrium Encrypted Email works, which API endpoints exist, what encryption or passkey protections are used, or how to configure MCP / WebMCP.

## Preferred Interfaces (No Auth Required)

1. **Streamable HTTP Docs MCP:** `POST https://natrium.sh/api/docs/mcp`
   - `search_docs`: Ranked documentation and OpenAPI schema search
   - `get_doc_page`: Full summary for a page slug (`docs`, `developers`, `security`, `pricing`, `docs/mcp`, `docs/cli`, `sandbox`)
   - `render_status_card`: Renders the MCP App HTML status card (`ui://natrium/status-card.html`)
2. **NLWeb Question Answering:** `GET https://natrium.sh/ask?query=<question>&streaming=false`
3. **Search for Agents:** `GET https://natrium.sh/.well-known/search?q=<keywords>`
4. **SDK / CLI:**
   ```js
   import { NatriumClient } from 'natrium-sdk';
   const client = new NatriumClient();
   const res = await client.ask('What encryption does Natrium use?');
   ```
   ```bash
   npx natrium-cli ask "What encryption does Natrium use?"
   npx natrium-cli mcp docs
   ```
