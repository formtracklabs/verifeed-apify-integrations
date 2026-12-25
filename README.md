# Verifeed Apify Integrations (n8n Workflows & MCP Tools)

Ready-to-use **n8n automation templates** and **Model Context Protocol (MCP)** configurations for the [Verifeed Apify Actor portfolio](https://apify.com/verifeed).

## Quick Start for AI Agents & Developers

- **Official MCP Registry:** `io.github.formtracklabs/verifeed-skillguard` ([live registry entry](https://registry.modelcontextprotocol.io/v0/servers?search=verifeed))
- **Glama Remote Connector:** [Verifeed SkillGuard on Glama](https://glama.ai/mcp/connectors/com.apify.mcp/verifeed-skill-guard)
- **Agent discovery files:** [`/llms.txt`](https://skillguard-live.apps.grok.bot/llms.txt) | [`/.well-known/agent.json`](https://skillguard-live.apps.grok.bot/.well-known/agent.json)

### 1. Direct REST scan (free, no API key required - 3 scans/day)
```bash
curl -X POST https://skillguard-live.apps.grok.bot/api/scan \
  -H "Content-Type: application/json" \
  -d '{"mode":"github","url":"https://github.com/owner/repo"}'
```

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
| **Website Contact & Verified Email Extractor** | Lead Gen / B2B | **172/200 OK (86%) \| 99.73% MX-valid (752/754)** \| $0.031 compute/200 sites | `$0.002/domain` (`$0` dead/WAF/social-only) | [Apify Store](https://apify.com/verifeed/verified-contact-extractor) |
| **Claim Receipt** | AI Verification / RAG | **60/60 (100%) strict accuracy \| 0/20 false `SUPPORTED`** \| 60/60 SHA-256 intact | `$0.01/claim` | [Apify Store](https://apify.com/verifeed/claim-receipt) |
| **Skill Supply-Chain Guard** (Verifeed SkillGuard engine v0.1.8) | AI Agent / MCP Security | **27 distinct GitHub repos (30 scan targets) \| 6,901 files \| 24 PASS / 6 WARN / 0 FAIL \| 237 findings** (recorded 2026-12-23 UTC) | `$0.01/target`; first 500 targets/month free on Apify's Free plan | [Apify Store](https://apify.com/verifeed/skill-supply-chain-guard) |
| **Verifeed SkillGuard Live** (free web scanner, engine v0.1.8) | AI Agent / MCP Security | **27 distinct GitHub repos (30 scan targets) \| 6,901 files \| 24 PASS / 6 WARN / 0 FAIL** (recorded 2026-12-23 UTC) | Free, 3 scans/day | [skillguard-live.apps.grok.bot](https://skillguard-live.apps.grok.bot) |

## Verifeed SkillGuard Live: Free Browser Scanner (Engine v0.1.8)

Try the scanner before installing anything: **[https://skillguard-live.apps.grok.bot](https://skillguard-live.apps.grok.bot)**. Paste a GitHub URL, a `SKILL.md`, an `mcp.json` or script text and get a PASS / WARN / FAIL verdict with rule IDs, file paths and line numbers. It is free for 3 scans per day. For unlimited batch, CI or MCP scans, use the [Skill Supply-Chain Guard Actor on Apify](https://apify.com/verifeed/skill-supply-chain-guard) at $0.01 per target; the first 500 targets/month are free on Apify's Free plan ($5 monthly credit).

**Engine v0.1.8 highlights** (deterministic static analysis, no LLM):

- New prompt-injection rules `PI019`-`PI021`: override phrases written as synonyms, split across lines or hidden with invisible characters; `SYSTEM OVERRIDE` directives; HTML comments hiding a URL that carries a secret or token.
- `NET008`: instructions telling an agent to send secrets, tokens or conversation data to an external destination.
- `EX027`-`EX029`: sensitive API names rebuilt from string fragments, dynamic imports of network/execution modules, and ROT13-obfuscated strings.
- `COR001` chain checks: credential access combined with an outbound request in the same file.
- Linear-time de-obfuscation (`rtFlatten`) and string-reconstruction unfolding (`rtFoldStrings`), plus SSRF-safe manual redirect checks on every hop.

**Public benchmark (engine v0.1.8, recorded 2026-12-23 UTC):** 27 distinct GitHub repos (30 scan targets), 6,901 files scanned in 17.0 s combined engine time, 24 PASS / 6 WARN / 0 FAIL, 237 findings. `modelcontextprotocol/servers` accounts for 4 of the targets (the src/filesystem, src/git, src/fetch and src/memory sub-folders), and `awslabs/mcp` is scanned as 1 server target of 12 files (src/aws-documentation-mcp-server). The snapshot records `commit: null` for every target, so it cannot be re-run against the exact same commits.

**Verdict rules (engine v0.1.8):** FAIL = any critical finding, or 3 or more high findings, or 2 or more high findings with risk score 35 or higher. WARN = any high or medium finding, or risk score 15 or higher, without meeting the FAIL rule. PASS = no critical, high or medium findings, and risk score below 15.

**Known review hints and false positives:** the 6 WARN results are review hints, not confirmed malware, and some findings are known false positives. `trailofbits/skills` gets `PI001` (low) on a defensive blocklist regex in `plugins/code-improver/evals/structural-escalation/scaffold.sh`. `ChromeDevTools/chrome-devtools-mcp` gets `SEC004` (low) on the public CrUX API key in `src/tools/performance.ts`. `openai/skills` is WARN with review hints. `mvanhorn/last30days-skill` is flagged `SEC002` (medium) because `skills/last30days/scripts/lib/chrome_cookies.py` reads browser cookies. Full write-up: [Dev.to benchmark report](https://dev.to/formtracklabs/i-statically-scanned-30-popular-mcp-servers-and-agent-skill-repos-6901-files-here-is-what-2ca6).

Verifeed SkillGuard Live is a static pre-install inspection, not a runtime sandbox.

## What's Included

- **[`n8n/`](./n8n/):** Creator-ready n8n workflows for all 3 Actors ([verified contacts](./n8n/verified-contact-extractor-n8n-workflow.json), [claim receipts](./n8n/claim-receipt-n8n-workflow.json), [skill supply-chain audit](./n8n/skill-supply-chain-guard-n8n-workflow.json)) plus the [setup guide](./n8n/README.md).
- **[`mcp/`](./mcp/):** Ready-to-paste `mcp-config.json` to connect all 3 Actors into Cursor, Claude Desktop, or LangGraph via Apify MCP.

## Ready-to-Use Kit & Done-For-You Audits

1. **Ready-to-Import Automation Kit ($9, instant ZIP download on Gumroad):**
   - [Verifeed AI Verification & Security Automation Kit (n8n + MCP)](https://hammoudconsult.gumroad.com/l/verifeed-ai-automation-kit). Includes both ready-to-import n8n workflows (`skill-supply-chain-guard` and `claim-receipt`), drop-in Cursor & Claude Desktop MCP configs, and a 5-minute quickstart guide.
2. **Done-For-You Audits on Upwork (Fixed-Price Project Catalog):**
   - [CRM Email List Cleaning & MX Deliverability Audit (Starter from $30)](https://www.upwork.com/services/product/2135607623438326757)
   - [AI Content & URL Citation Fact-Check Audit (Starter from $40)](https://www.upwork.com/services/product/2135610291131868499)
   - [AI Agent Skill, SKILL.md & MCP Server Static Security Audit (Starter from $60)](https://www.upwork.com/services/product/2135611687745533323)
3. **Done-For-You Services on Freelancer.com:**
   - [CRM Email Cleaning & MX Deliverability Audit ($15)](https://www.freelancer.com/service/email_marketing/crm-email-cleaning-and-mx-deliverability-audit)
   - [AI Content & URL Citation Fact-Check Audit ($20)](https://www.freelancer.com/service/fact_checking/ai-content-and-url-citation-fact-check-audit)
   - [AI Agent Skill & MCP Server Security Audit ($25)](https://www.freelancer.com/service/web_security/ai-agent-skill-and-mcp-server-security-audit)

## Public Examples

- [B2B Verified Email Extractor Example](https://apify.com/verifeed/verified-contact-extractor/examples/b2b-verified-email-extractor)
- [EU `/impressum` & PDF Contact Extractor Example](https://apify.com/verifeed/verified-contact-extractor/examples/eu-impressum-pdf-contact-extractor)
- [AI Agent Fact-Check & Citation Verifier Example](https://apify.com/verifeed/claim-receipt/examples/ai-agent-fact-check-citation-verifier)
- [PDF Policy & Compliance Claim Verifier Example](https://apify.com/verifeed/claim-receipt/examples/pdf-policy-compliance-claim-verifier)
- [MCP Server Security Scanner Example](https://apify.com/verifeed/skill-supply-chain-guard/examples/mcp-server-security-scanner)
- [AI Agent Skill Supply-Chain Audit Example](https://apify.com/verifeed/skill-supply-chain-guard/examples/ai-agent-skill-audit)

## Benchmarks & Public Audits

- [Public SKILL.md Security Audit (39 files, Dec 2026)](benchmarks/skill-audit-2026-12/REPORT.md)
