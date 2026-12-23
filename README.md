# Verifeed Apify Integrations (n8n Workflows & MCP Tools)

Ready-to-use **n8n automation templates** and **Model Context Protocol (MCP)** configurations for the [Verifeed Apify Actor portfolio](https://apify.com/verifeed).

## Live Actors & Verified Benchmarks

| Actor | Category | Verified Benchmark | Pricing | Store Link |
|---|---|---|---|---|
| **Website Contact & Verified Email Extractor** | Lead Gen / B2B | **172/200 OK (86%) · 99.73% MX-valid (752/754)** · $0.031 compute/200 sites | `$0.002/domain` (`$0` dead/WAF/social-only) | [Apify Store](https://apify.com/verifeed/verified-contact-extractor) |
| **Claim Receipt** | AI Verification / RAG | **60/60 (100%) strict accuracy · 0/20 false `SUPPORTED`** · 60/60 SHA-256 intact | `$0.01/claim` | [Apify Store](https://apify.com/verifeed/claim-receipt) |
| **Skill Supply-Chain Guard** | AI Agent / MCP Security | **45/45 (100%) accuracy · 15/15 attacks caught · 0 false fails on Trail of Bits & Anthropic** | `$0.01/target` | [Apify Store](https://apify.com/verifeed/skill-supply-chain-guard) |

## What's Included

- **[`n8n/`](./n8n/):** Creator-ready n8n workflows for all 3 Actors ([verified contacts](./n8n/verified-contact-extractor-n8n-workflow.json), [claim receipts](./n8n/claim-receipt-n8n-workflow.json), [skill supply-chain audit](./n8n/skill-supply-chain-guard-n8n-workflow.json)) plus the [setup guide](./n8n/README.md).
- **[`mcp/`](./mcp/):** Ready-to-paste `mcp-config.json` to connect all 3 Actors into Cursor, Claude Desktop, or LangGraph via Apify MCP.

## Ready-to-Use Kit & Done-For-You Audits

1. **Ready-to-Import Automation Kit ($19, instant ZIP download on Gumroad):**
   - [Verifeed AI Verification & Security Automation Kit (n8n + MCP)](https://hammoudconsult.gumroad.com/l/verifeed-ai-automation-kit) — includes both ready-to-import n8n workflows (`skill-supply-chain-guard` and `claim-receipt`), drop-in Cursor & Claude Desktop MCP configs, and a 5-minute quickstart guide.
2. **Done-For-You Audits on Upwork (Fixed-Price Project Catalog):**
   - [AI Agent Skill, SKILL.md & MCP Static Security Audit ($60–$250)](https://www.upwork.com/services/product/2135611687745533323)
   - [AI Content & URL Citation Fact-Check Audit with Evidence Report ($40–$180)](https://www.upwork.com/services/product/2135610291131868499)
   - [CRM Email List Cleaning & MX Deliverability Audit ($30–$150)](https://www.upwork.com/services/product/2135607623438326757)

## Public Examples

- [B2B Verified Email Extractor Example](https://apify.com/verifeed/verified-contact-extractor/examples/b2b-verified-email-extractor)
- [EU `/impressum` & PDF Contact Extractor Example](https://apify.com/verifeed/verified-contact-extractor/examples/eu-impressum-pdf-contact-extractor)
- [AI Agent Fact-Check & Citation Verifier Example](https://apify.com/verifeed/claim-receipt/examples/ai-agent-fact-check-citation-verifier)
- [PDF Policy & Compliance Claim Verifier Example](https://apify.com/verifeed/claim-receipt/examples/pdf-policy-compliance-claim-verifier)
- [MCP Server Security Scanner Example](https://apify.com/verifeed/skill-supply-chain-guard/examples/mcp-server-security-scanner)
- [AI Agent Skill Supply-Chain Audit Example](https://apify.com/verifeed/skill-supply-chain-guard/examples/ai-agent-skill-audit)

## Benchmarks & Public Audits

- [Public SKILL.md Security Audit (39 files, Dec 2026)](benchmarks/skill-audit-2026-12/REPORT.md)
