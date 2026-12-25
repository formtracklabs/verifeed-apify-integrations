# MCP Setup: Verifeed Apify Actors (Cursor, Claude Desktop, LangGraph)

Connect all three Verifeed Apify Actors directly as **Model Context Protocol (MCP)** tools using Apify's hosted MCP server (`https://mcp.apify.com`).

## Quick Config (`mcp-config.json`)

Add the snippet in `mcp-config.json` to your Cursor (`.cursor/mcp.json`) or Claude Desktop MCP config and replace `YOUR_APIFY_API_TOKEN` with your Apify API token.

## Available MCP Tools

1. **`verifeed/verified-contact-extractor`** (`$0.002/domain`, `$0` on dead/blocked/social-only): Extracts B2B emails, phones, and social links with DNS/MX/SPF/DMARC verification, EU `/impressum`, PDFs, and Cloudflare/ROT13 decoding (**99.73% MX-valid** across 200 US & EU companies).
2. **`verifeed/claim-receipt`** (`$0.01/claim`): Verifies LLM/RAG claims against live web pages and PDFs with deterministic lexical matching and SHA-256 tamper-evident receipts (**60/60 accuracy**, **0% false-claim `SUPPORTED`**).
3. **`verifeed/skill-supply-chain-guard`** (`$0.01/target`): Scans AI agent skills (`SKILL.md`), MCP configs, and GitHub repos for prompt-injection exfiltration, `curl | bash` droppers, obfuscated payloads, and SSRF. Public benchmark with engine v0.1.8: 27 distinct GitHub repos (30 scan targets), 6,901 files, 24 PASS / 6 WARN / 0 FAIL. The first 500 targets/month are free on Apify's Free plan.
