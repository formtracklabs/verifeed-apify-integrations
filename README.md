# Verifeed Apify Integrations (n8n Workflows & MCP Tools)

Ready-to-use **n8n automation templates** and **Model Context Protocol (MCP)** configurations for the [Verifeed Apify Actor portfolio](https://apify.com/verifeed).

## Quick Start for AI Agents & Developers

Listed in the **Official MCP Registry** as `io.github.formtracklabs/verifeed-skillguard` ([live registry entry](https://registry.modelcontextprotocol.io/v0/servers?search=verifeed)).

### 1. Direct REST scan (free, no API key required â€” 3 scans/day)
```bash
curl -X POST https://skillguard-live.apps.grok.bot/api/scan \
  -H "Content-Type: application/json" \
  -d '{"mode":"github","url":"https://github.com/owner/repo"}'
```
Agent discovery files: [`/llms.txt`](https://skillguard-live.apps.grok.bot/llms.txt) Â· [`/.well-known/agent.json`](https://skillguard-live.apps.grok.bot/.well-known/agent.json)

### 2. Connect via MCP (Cursor, Claude Desktop, Cline, LangGraph)
```json
{
  "mcpServers": {
    "verifeed-skillguard": {
      "url": "https://mcp.apify.com/?tools=verifeed/verified-contact-extractor,verifeed/claim-receipt,verifeed/skill-supply-chain-guard",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## Live Actors & Verified Benchmarks

| Actor | Category | Verified Benchmark | Pricing | Store Link |
|---|---|---|---|---|
| **Website Contact & Verified Email Extractor** | Lead Gen / B2B | **172/200 OK (86%) Â· 99.73% MX-valid (752/754)** Â· $0.031 compute/200 sites | `$0.002/domain` (`$0` dead/WAF/social-only) | [Apify Store](https://apify.com/verifeed/verified-contact-extractor) |
| **Claim Receipt** | AI Verification / RAG | **60/60 (100%) strict accuracy Â· 0/20 false `SUPPORTED`** Â· 60/60 SHA-256 intact | `$0.01/claim` | [Apify Store](https://apify.com/verifeed/claim-receipt) |
| **Skill Supply-Chain Guard** | AI Agent / MCP Security | **45/45 (100%) accuracy Â· 15/15 attacks caught Â· 0 false fails on Trail of Bits & Anthropic** | `$0.01/target` | [Apify Store](https://apify.com/verifeed/skill-supply-chain-guard) |
| **SkillGuard Live** (free web scanner, engine v0.1.8) | AI Agent / MCP Security | **30 public skill & MCP repos Â· 6,901 files Â· 24 PASS / 6 WARN / 0 FAIL** (recorded 2026-12-23 UTC) | Free, 3 scans/day | [skillguard-live.apps.grok.bot](https://skillguard-live.apps.grok.bot) |

## SkillGuard Live: Free Browser Scanner (Engine v0.1.8)

Try the scanner before installing anything: **[https://skillguard-live.apps.grok.bot](https://skillguard-live.apps.grok.bot)**. Paste a GitHub URL, a `SKILL.md`, an `mcp.json` or script text and get a PASS / WARN / FAIL verdict with rule IDs, file paths and line numbers. It is free for 3 scans per day. For unlimited batch, CI or MCP scans, use the [Skill Supply-Chain Guard Actor on Apify](https://apify.com/verifeed/skill-supply-chain-guard) at $0.01 per target.

**Engine v0.1.8 highlights** (deterministic static analysis, no LLM):

- New prompt-injection rules `PI019`â€“`PI021`: override phrases written as synonyms, split across lines or hidden with invisible characters; `SYSTEM OVERRIDE` directives; HTML comments hiding a URL that carries a secret or token.
- `NET008`: instructions telling an agent to send secrets, tokens or conversation data to an external destination.
- `EX027`â€“`EX029`: sensitive API names rebuilt from string fragments, dynamic imports of network/execution modules, and ROT13-obfuscated strings.
- `COR001` chain checks: credential access combined with an outbound request in the same file.
- Linear-time de-obfuscation (`rtFlatten`) and string-reconstruction unfolding (`rtFoldStrings`), plus SSRF-safe manual redirect checks on every hop.

**Verified 30-repo benchmark (engine v0.1.8, recorded 2026-12-23 UTC):** 30 public skill and MCP repositories, 6,901 files scanned in 17.0 s combined engine time, 24 PASS / 6 WARN / 0 FAIL, 237 findings. The WARN results are review hints. For example, `mvanhorn/last30days-skill` is flagged `SEC002` (medium) because `skills/last30days/scripts/lib/chrome_cookies.py` reads browser cookies.

SkillGuard Live is a static pre-install inspection, not a runtime sandbox.

## What's Included

- **[`n8n/`](./n8n/):** Creator-ready n8n workflows for all 3 Actors ([verified contacts](./n8n/verified-contact-extractor-n8n-workflow.json), [claim receipts](./n8n/claim-receipt-n8n-workflow.json), [skill supply-chain audit](./n8n/skill-supply-chain-guard-n8n-workflow.json)) plus the [setup guide](./n8n/README.md).
- **[`mcp/`](./mcp/):** Ready-to-past










































