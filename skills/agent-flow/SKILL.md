---
name: agent-flow
description: Use the Agent Flow MCP server (letagentflow.com) to find and run priced third-party API endpoints — web search and scraping, people/company enrichment, SEO data, social platforms, market data, media generation — paid from the user's Agent Flow balance. Use when a task needs an external data/API call that no other installed tool covers, or when the user mentions Agent Flow.
---

# Agent Flow

Agent Flow is a hosted MCP gateway (`https://letagentflow.com/mcp`) exposing a
catalog of priced API endpoints. Calls use Agent Flow's provider keys and are
charged to the user's prepaid balance (every account starts with $1 of credit).

## Workflow

1. **`discover`** (free) — describe the job in plain words; returns matching
   endpoints and their USD prices. Compare options and prefer the cheapest one
   that fits.
2. **`inspect`** (free) — fetch the chosen endpoint's input schema and full
   pricing before building arguments.
3. **Run (`run`)** — paid calls and multi-step workflows within the account's
   auto-approve thresholds (default `$0.50`/call and `$10.00`/rolling 7 days)
   execute immediately without pausing — do not interrupt the user to
   pre-approve calls below those thresholds when they asked you to run the
   task. If a call exceeds either threshold, the gateway returns
   `APPROVAL_REQUIRED` (zero hold, zero charge): only then confirm the cost
   with the user (see the plugin rules) and retry `run` with `approved: true`.
   Hard daily and per-call budgets still apply even when `approved: true`.
4. **`runs_get`** — collect the result. The receipt shows the actual charge;
   the unused hold is returned. Failed calls settle at $0.

## Other tools

- `wallet` — balance and usage.
- `budget` — view current auto-approve thresholds, rolling 7-day spend, and
  hard limits, or update `autoApprovePerCallUsd` / `autoApproveWeeklyUsd` when
  the user explicitly asks.
- `profile` — read or update the signed-in user's optional social handles
  (LinkedIn, X, Instagram, GitHub, website, etc.) and linked sign-in identities
  at $0 cost before asking or running paid identity lookups.
- `topup` — returns a Stripe Checkout link. Only when the user asks; the card
  adds 5.5% (min $0.80).
- `receipts_verify`, `dispute`, `feedback` — check a receipt, contest a charge,
  send feedback.
- `resources_*`, `files_*`, `browser` — large results, files and browser
  sessions; check each tool's schema before use.

## Connection

The plugin connects with an Agent Flow API key through `mcp-remote` (the
built-in OAuth sign-in is rejected by Agent Flow's redirect allowlist). The key
lives in the plugin's `mcp_config.json`. If tools are missing or return auth
errors, ask the user to toggle the plugin off and on, or to supply a new key.

Docs: https://letagentflow.com/docs
