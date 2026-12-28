# EveryNurseJob MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-udbhav8-everynursejob-mcp-8e166b33/badge.svg)](https://www.tensorblock.co/mcp/servers/github-udbhav8-everynursejob-mcp-8e166b33)

Search 360,000+ open US nursing and healthcare jobs from any MCP client. EveryNurseJob reads every job from the employer's own careers site: hospitals, nursing homes and dialysis centers. It does not list staffing-agency reposts.

- **MCP endpoint:** `https://everynursejob.com/mcp` (Streamable HTTP, stateless, JSON-RPC 2.0)
- **Auth:** none. No API key.
- **REST API:** `GET https://everynursejob.com/api/jobs` ([OpenAPI 3.1](https://everynursejob.com/openapi.json))
- **Docs:** https://everynursejob.com/api-docs/
- **Registry name:** `io.github.Udbhav8/everynursejob`

This repository holds the registry metadata and client setup for the hosted server. The server runs at everynursejob.com. There is nothing to install.

## Tools

All four tools are read-only (`readOnlyHint: true`, `idempotentHint: true`).

| Tool | What it does | Key inputs |
| --- | --- | --- |
| `search_jobs` | Search open jobs. Returns jobs, applied filters, ignored parameters, facet counts and `next_cursor`. | `text`, `q`, `state`, `city`, `near` + `radius`, `profession` (`RN`, `LPN_LVN`, `CNA`, `NP`, `CRNA`, …), `specialty` (`icu`, `ed`, `l_and_d`, `nicu`, `or`, …), `job_type` (`staff`, `prn`, `travel`, `contract`, `internship_residency`), `shift`, `shift_hours`, `schedule`, `licensed_in`, `licensed_compact`, `certification`, `experience`, `new_grad`, `pay_min`, `sign_on`, `posted_within`, `sort`, `limit`, `cursor` |
| `get_filters` | List every `search_jobs` filter with its allowed values, labels, sorts, radii and `posted_within` windows. | `filter` (optional) |
| `get_job` | Get one job by its numeric ID. | `id` (required) |
| `show_job_cards` | Show up to 10 jobs from `search_jobs` as cards in clients that support MCP Apps (other clients receive the same job facts as JSON). | `ids` (required, 1–10 numeric job IDs) |

Each job has a detail page (`page`, `https://everynursejob.com/job/<id>-<slug>/`) and an apply link (`url`, `https://everynursejob.com/go/<id>`). The apply link opens the employer's posting after a free sign-up. Jobs close often, so confirm that a job is still open before you rely on it.

## Setup

### Claude (claude.ai and Claude Desktop)

Go to **Settings → Connectors → Add custom connector**. Set the URL to `https://everynursejob.com/mcp`. Leave authentication empty.

If your Claude Desktop version supports only local servers, add this to `claude_desktop_config.json`:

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

### Claude Code

```bash
claude mcp add --transport http everynursejob https://everynursejob.com/mcp
```

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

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

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "everynursejob": {
      "serverUrl": "https://everynursejob.com/mcp"
    }
  }
}
```

### Cline

Open **MCP Servers → Remote Servers**, add a Streamable HTTP server with URL `https://everynursejob.com/mcp` and no authentication — or add it to `cline_mcp_settings.json`:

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

### VS Code (GitHub Copilot)

`.vscode/mcp.json`:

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

`~/.codex/config.toml`:

```toml
[mcp_servers.everynursejob]
url = "https://everynursejob.com/mcp"
```

### ChatGPT

Turn on **Settings → Apps & Connectors → Advanced settings → Developer mode**. Then create a connector with the URL `https://everynursejob.com/mcp` and authentication **No authentication**.

## Example prompts

- "Find night-shift ICU RN jobs in Houston that pay at least $45 an hour."
- "Which hospitals in Ohio have new-grad RN residency programs open right now?"
- "Show PRN L&D nurse jobs within 25 miles of Denver posted in the last 7 days."
- "List travel CRNA jobs in California and group them by employer."
- "What filters can I use to search for dialysis nurse jobs?"
- "Get the details for job 6715952 and tell me the shift and pay."

## Try it with curl

```bash
curl -s https://everynursejob.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_jobs","arguments":{"profession":"RN","specialty":"icu","state":"TX","shift":"nights","limit":3}}}'
```

```bash
curl -s 'https://everynursejob.com/api/jobs?limit=1'
```

## Limits and attribution

- 60 requests per minute per IP and 2,500 job results per hour per IP. Use filters instead of paging through the whole index.
- Credit "EveryNurseJob (https://everynursejob.com/), read from employers' own careers sites".
- Responses never contain employer posting URLs. Use the `url` apply link.

## Support & Legal

- **Privacy Policy:** https://everynursejob.com/privacy/
- **Terms of Service:** https://everynursejob.com/terms/
- **Support:** hello@everynursejob.com

## License

The contents of this repository are MIT licensed. See [LICENSE](LICENSE). Job data belongs to EveryNurseJob and the employers. Use of the hosted API follows the terms at https://everynursejob.com/terms/.
