# Installing Burs-IA (for AI agents)

Burs-IA is a **remote** MCP server. There is nothing to download, build or run locally, and no API key or account is needed.

## Steps

1. Add this entry to the MCP settings file of the client (in Cline: `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "burs-ia": {
      "type": "streamableHttp",
      "url": "https://burs-ia.com/mcp"
    }
  }
}
```

2. Reload the MCP servers. No environment variables are required.

3. Verify: the server should list tools such as `bursia_verify_mcp`, `pq_ready`, `sirven` and `ruta`. A quick first call is `sirven` (lists MCP servers that answer right now).

## Notes

- Transport: Streamable HTTP. Clients that only support local (stdio) servers cannot connect directly.
- Opening the URL in a browser returns `method_not_allowed`; that is expected.
- All checks are read-only. These are technical checks, not security certifications.
