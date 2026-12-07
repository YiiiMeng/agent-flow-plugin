# Agent Flow Plugin

Connects your AI agent to the [Agent Flow](https://letagentflow.com) hosted MCP gateway (`https://letagentflow.com/mcp`) — a single prepaid balance for pay-per-use third-party APIs including web search and scraping, people/company enrichment, SEO data, social platforms, market data, and media generation.

## Features

- **Remote MCP Server** (`https://letagentflow.com/mcp`) over Streamable HTTP with OAuth 2.1 + PKCE sign-in (Google, GitHub, or email).
- **Agent Flow Skill** (`skills/agent-flow/SKILL.md`) guiding the `discover -> inspect -> confirm -> run -> runs_get` workflow.
- **Spending Guardrails** (`rules/AGENTS.md`) requiring explicit price confirmation before any paid run and reporting actual receipt charges afterward.

## Installation

### Antigravity

Install from the Antigravity Agent Marketplace, or directly from GitHub:

```bash
agy plugin install github.com/YiiiMeng/agent-flow-plugin
```

### Claude Code

```bash
claude mcp add --transport http agent-flow https://letagentflow.com/mcp
```

## Pricing & Accounts

Every new account starts with $1 of promotional credit. `discover`, `inspect`, `runs_get`, `runs_list`, `wallet`, `receipts_verify`, and `files_*` are free; only `run` calls spend balance, and failed calls settle at $0.

## Documentation & Policies

- Documentation: https://letagentflow.com/docs
- Tools Catalog: https://letagentflow.com/tools
- Privacy Policy: https://letagentflow.com/privacy
- Terms of Service: https://letagentflow.com/terms
