# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in this plugin or the Agent Flow gateway (`https://letagentflow.com`), please report it privately via GitHub Security Advisories or by contacting the Agent Flow team through https://letagentflow.com/docs.

## Authentication & Data Handling

- This plugin contains **no hardcoded credentials, API keys, or local shell hooks**.
- All MCP requests connect over HTTPS (`https://letagentflow.com/mcp`) using OAuth 2.1 with PKCE (`S256`).
- Data retention and privacy practices are documented at https://letagentflow.com/privacy.
