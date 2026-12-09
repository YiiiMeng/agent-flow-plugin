# Agent Flow — Automated Agent Installation (`llms-install.md`)

Connects your AI coding agent (Cline, Claude Code, Cursor, VS Code, Windsurf, Antigravity) to the hosted **Agent Flow** MCP gateway (`https://letagentflow.com/mcp`).

## Remote Streamable HTTP MCP Configuration (Recommended)

Add the following remote MCP server entry to your client's MCP configuration file:

```json
{
  "mcpServers": {
    "agent-flow": {
      "type": "streamableHttp",
      "url": "https://letagentflow.com/mcp"
    }
  }
}
```

- **Transport**: Streamable HTTP (`https://letagentflow.com/mcp`)
- **Authentication**: OAuth 2.1 with PKCE (`S256`), RFC 9728 & RFC 8414 auto-discovery, DCR & CIMD supported. When prompted, sign in with Google, GitHub, or Email code.
- **No local binary or API key setup required** for interactive OAuth clients.

## Alternative: CLI / API Key Connection

If your client does not support OAuth 2.1 yet, generate an API key at `https://letagentflow.com/app` and pass it as a Bearer header:

```json
{
  "mcpServers": {
    "agent-flow": {
      "type": "streamableHttp",
      "url": "https://letagentflow.com/mcp",
      "headers": {
        "Authorization": "Bearer af_YOUR_API_KEY"
      }
    }
  }
}
```

## Verify Installation

Call the free read-only tool `discover` with `{"query": "web search"}` or `wallet` with `{}` to confirm connectivity.

- Docs: https://letagentflow.com/docs
- Privacy: https://letagentflow.com/privacy
