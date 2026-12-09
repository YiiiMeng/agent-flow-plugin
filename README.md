# Agent Flow Plugin

Connects your AI agent to the [Agent Flow](https://letagentflow.com) hosted MCP gateway (`https://letagentflow.com/mcp`) — a single prepaid balance for pay-per-use third-party APIs including web search and scraping, people and company enrichment, SEO data, social platforms, market data, and media generation. Failed calls settle at $0.

## Features

- **Remote MCP Server** (`https://letagentflow.com/mcp`) over Streamable HTTP with OAuth 2.1 + PKCE (`S256`) sign-in (Google, GitHub, or email code).
- **Agent Flow Skill** (`skills/agent-flow/SKILL.md`) guiding the `discover -> inspect -> confirm -> run -> runs_get` workflow.
- **Spending Guardrails** (`rules/AGENTS.md`) requiring explicit price confirmation before any paid run and reporting actual receipt charges afterward.

## One-Click Install

- **VS Code**: [Install in VS Code](vscode:mcp/install?%7B%22name%22%3A%22agent-flow%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fletagentflow.com%2Fmcp%22%7D)
- **Cursor**: [Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=agent-flow&config=eyJ1cmwiOiJodHRwczovL2xldGFnZW50Zmxvdy5jb20vbWNwIn0=)
- **LM Studio**: [Install in LM Studio](https://lmstudio.ai/install-mcp?name=agent-flow&config=eyJ1cmwiOiJodHRwczovL2xldGFnZW50Zmxvdy5jb20vbWNwIn0=)

## Manual Installation

### Antigravity

```bash
agy plugin install github.com/YiiiMeng/agent-flow-plugin
```

### Claude Code

```bash
claude mcp add --transport http agent-flow https://letagentflow.com/mcp
```

### Windsurf / Devin Desktop (`mcp_config.json`)

```json
{
  "mcpServers": {
    "agent-flow": {
      "serverUrl": "https://letagentflow.com/mcp"
    }
  }
}
```

### Cline

See [`llms-install.md`](./llms-install.md) for automated setup instructions.

## Pricing & Accounts

`discover`, `inspect`, `runs_get`, `runs_list`, `wallet`, `retention`, `receipts_verify`, and `files_*` are free; only `run` calls spend balance, and failed calls settle at $0.

## Documentation & Policies

- Website: https://letagentflow.com
- Documentation: https://letagentflow.com/docs
- Tools Catalog: https://letagentflow.com/tools
- Privacy Policy: https://letagentflow.com/privacy
- Terms of Service: https://letagentflow.com/terms
