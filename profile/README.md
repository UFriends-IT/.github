# Ufriends IT — Developer Ecosystem

**Nigeria's AI-Native VTU & Identity Infrastructure**

[Developer Docs](https://www.ufriends.com.ng/docs) · [AI & MCP Guide](https://www.ufriends.com.ng/docs/ai-integration) · [OpenAPI 3.1](https://www.ufriends.com.ng/openapi.json) · [llms-full.txt](https://www.ufriends.com.ng/llms-full.txt) · [Hosted MCP](https://www.ufriends.com.ng/mcp)

---

Ufriends IT powers **wholesale cheap data** (MTN SME/Gifting, Airtel, Glo, 9mobile), **lawful BVN & NIN modification workflows**, **instant verified NIN & BVN PDF slips** (Regular, Standard, Premium, VNIN), **utility bills, exam PINs, CAC registration, POS terminals**, and an AI-native **Developer API v1** (33 endpoints, zero-debit Sandbox Mode, scoped midnight-WAT spend-capped keys, and HMAC-SHA256 webhooks).

## Official Repositories & Packages

| Repository | Package / Endpoint | Install / Connect |
|---|---|---|
| [UFriends-IT/mcp](https://github.com/UFriends-IT/mcp) | `@ufriends/mcp` (npm) + Hosted Streamable HTTP | `npx -y @ufriends/mcp` or `https://www.ufriends.com.ng/mcp` |
| [UFriends-IT/sdk-node](https://github.com/UFriends-IT/sdk-node) | `@ufriends/sdk` (npm, includes `/ai-tools`) | `npm install @ufriends/sdk` |
| [UFriends-IT/sdk-python](https://github.com/UFriends-IT/sdk-python) | `ufriends` (PyPI, sync + async `httpx`) | `pip install ufriends` |
| [UFriends-IT/sdk-php](https://github.com/UFriends-IT/sdk-php) | `ufriends/sdk` (Packagist, PHP 8.1+ & Laravel) | `composer require ufriends/sdk` |
| [UFriends-IT/agent-skills](https://github.com/UFriends-IT/agent-skills) | Antigravity, Cursor, Claude Code & Windsurf Rules | Clone or drop into `.agents/skills/`, `.cursor/rules/`, `CLAUDE.md` |

## 30-Second AI IDE Quickstart (MCP)

Connect Google Antigravity, Cursor, Claude Code, or Windsurf — Tier 1 docs/schema/fixture tools work with **zero API key**:

```json
{
  "mcpServers": {
    "ufriends": {
      "command": "npx",
      "args": ["-y", "@ufriends/mcp"],
      "env": {
        "UFRIENDS_API_KEY": "sk_test_your_sandbox_key"
      }
    }
  }
}
```

Or use the hosted Streamable HTTP endpoint directly: `https://www.ufriends.com.ng/mcp`.

## Security-First Design for AI Agents & Fintechs

- **Sandbox-First (`sk_test_`):** Zero wallet debit, deterministic NIN (`12345678901`) & BVN (`22222222222`) fixtures, watermarked sample PDF slips.
- **Scoped & Spend-Capped Live Keys (`sk_live_sc_`):** 12 granular scopes, SHA-256 hashed at rest, atomic daily NGN spend ceilings resetting at midnight WAT (`Africa/Lagos`).
- **Idempotency & Signed Webhooks:** UUID `idempotencyKey` replay protection + constant-time HMAC-SHA256 `X-Ufriends-Signature` verification built into every SDK.
