# Installing the Rolling Style MCP server (instructions for AI agents)

Rolling Style is a **hosted, remote MCP server**. There is nothing to download, build or run locally, and no API key,
account or environment variable is needed.

- Transport: Streamable HTTP
- URL: `https://rollingstyle.org/mcp`
- Auth: none
- Tools: `search_listings`, `get_listing`, `price_guide` (all read-only)

## Steps

1. Open the user's MCP settings file for the current client (for Cline: `cline_mcp_settings.json`).
2. Add this entry inside `mcpServers` (keep any existing servers):

```json
"rollingstyle": {
  "type": "streamableHttp",
  "url": "https://rollingstyle.org/mcp",
  "disabled": false,
  "autoApprove": []
}
```

   Some clients use `"type": "http"` instead of `"streamableHttp"`: use whichever the client documents for remote HTTP servers.

3. Save the file. The client connects automatically.
4. If the client cannot connect to remote HTTP servers, use the stdio bridge (Node.js 18+):

```json
"rollingstyle": {
  "command": "npx",
  "args": ["-y", "mcp-remote", "https://rollingstyle.org/mcp"]
}
```

## Check it works

Call `search_listings` with `{"query": "evening dress", "max_results": 3}`. Each listing should come back with a price in ₪
and a `https://rollingstyle.org/i?id=` link.
