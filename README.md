# TUSKOS.AI Extension for Gemini CLI

Connect **Gemini CLI** to your **TUSKOS.AI** studio over OAuth 2.1 Streamable HTTP MCP (`https://tuskos.ai/api/mcp`) with slash commands, portable GEO/AIO skills, and a Tier-2 safety policy guarding credit-spending tools.

## Install

```bash
gemini extensions install https://github.com/tuskos-ai/tuskos-gemini
```

Or link locally during development:
```bash
gemini extensions link ./plugins/gemini-cli
```

> **Note on other Gemini surfaces:**
> - **Google Antigravity:** Install `plugins/agent-plugin/` (Agent Plugins 1.0.0 with `extensions["google.antigravity"]`).
> - **Gemini Consumer App (`gemini.google.com`):** Add `https://tuskos.ai/api/mcp` under *Settings → Connected Apps → Custom apps → Add a custom app* (currently restricted by Google to US personal Google accounts, 18+, English, Keep Activity enabled).
> - **Gemini Enterprise (GCP):** Register `https://tuskos.ai/api/mcp` as a Custom MCP Server data store with OAuth 2.0 + PKCE.
> - **Gemini in Google Workspace side panel:** Currently locked by Google to selected partners and unavailable to third-party MCP servers.

## Included Slash Commands
- `/tuskos:audit` — Inspect organic AI visibility, missed questions, and launch confirmed audits.
- `/tuskos:fix-geo` — Apply exact confirmed-facts `llms.txt`, JSON-LD, and `robots.txt` fixes in your repo.
- `/tuskos:draft-play` — Ask whether TUSKOS Playmaker (designed drafts) or Gemini (`$0`) should draft a play, with full TUSKOS validation before saving for Studio approval.
- `/tuskos:verify` — Run TUSKOS's free (`$0`) live-site Check My Fix verifier on technical plays.
