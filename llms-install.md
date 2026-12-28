# Installing EveryNurseJob MCP Server

EveryNurseJob is a hosted, read-only remote MCP server for searching open US nursing and healthcare jobs read directly from employers' own careers sites. There is nothing to build or install locally, and no API key or authentication is required.

- **Endpoint:** `https://everynursejob.com/mcp`
- **Transport:** Streamable HTTP (`streamableHttp` / `streamable-http`), stateless JSON-RPC 2.0
- **Authentication:** None required
- **Tools (all read-only):** `search_jobs`, `get_filters`, `get_job`, `show_job_cards`

## Step-by-step installation for Cline

1. Locate Cline's MCP settings file (`cline_mcp_settings.json`) — or open **MCP Servers → Remote Servers** in Cline.
2. Add the `everynursejob` server entry under `mcpServers` (preserving any existing servers):

```json
{
  "mcpServers": {
    "everynursejob": {
      "type": "streamableHttp",
      "url": "https://everynursejob.com/mcp"
    }
  }
}
```

3. Save the file. No environment variables, headers, or credentials are needed.
4. Verify the connection by listing tools (you should see `search_jobs`, `get_filters`, `get_job`, and `show_job_cards`) or running a quick `get_filters` call.

## Other MCP clients

### Claude Code

```bash
claude mcp add --transport http everynursejob https://everynursejob.com/mcp
```

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "everynursejob": {
      "url": "https://everynursejob.com/mcp"
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "everynursejob": {
      "serverUrl": "https://everynursejob.com/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "everynursejob": {
      "type": "http",
      "url": "https://everynursejob.com/mcp"
    }
  }
}
```

### OpenAI Codex CLI

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.everynursejob]
url = "https://everynursejob.com/mcp"
```

### Claude (claude.ai and Claude Desktop)

Go to **Settings → Connectors → Add custom connector**, set the URL to `https://everynursejob.com/mcp`, and leave authentication empty. For Claude Desktop versions that only support local stdio servers, bridge via `mcp-remote` in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "everynursejob": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://everynursejob.com/mcp"]
    }
  }
}
```

### ChatGPT

Enable **Settings → Apps & Connectors → Advanced settings → Developer mode**, then create a connector with URL `https://everynursejob.com/mcp` and **No authentication**.

## Support & documentation

- **Docs:** https://everynursejob.com/api-docs/
- **Privacy Policy:** https://everynursejob.com/privacy/
- **Terms of Service:** https://everynursejob.com/terms/
- **Support:** hello@everynursejob.com
