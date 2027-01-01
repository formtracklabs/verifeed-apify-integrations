---
name: verifeed-skillguard
description: Deterministic pre-install static security scanner for third-party AI agent skills (SKILL.md), MCP server repos, and rule files. Use before installing or running any untrusted agent skill, MCP server, or GitHub repo.
---

# Verifeed SkillGuard

Deterministic static analysis (engine v0.1.8, no LLM) for third-party AI agent skills, MCP server repositories, and agent rule files. It returns a PASS, WARN, or FAIL verdict, a risk score from 0 to 100, and findings with rule IDs, file paths, and line numbers.

## When to invoke

Use this skill before installing or running any untrusted agent skill, MCP server, Claude/agent rule file, or GitHub repository, and again after a dependency or skill update.

## Free scan (no API key)

One GitHub repository per request. Limit: 3 live scans per IP per 24 hours.

```bash
curl -X POST https://skillguard-live.apps.grok.bot/api/scan \
  -H "Content-Type: application/json" \
  -d '{"mode":"github","url":"https://github.com/<owner>/<repo>"}'
```

Paste a file instead of a repository:

```bash
curl -X POST https://skillguard-live.apps.grok.bot/api/scan \
  -H "Content-Type: application/json" \
  -d '{"mode":"paste","filename":"SKILL.md","content":"..."}'
```

Pasted content is capped at 200 KB. The response includes `verdict`, `riskScore`, `findings`, `commit`, `remaining`, and `resetAt`.

## Public baseline

- Public benchmark dataset: https://skillguard-live.apps.grok.bot/benchmark.json
- Per-repo report: https://skillguard-live.apps.grok.bot/r/{owner}/{repo}
- Example: https://skillguard-live.apps.grok.bot/r/anthropics/skills

The baseline covers 27 distinct GitHub repos (30 scan targets) and 6,901 files. `modelcontextprotocol/servers` accounts for 4 sub-folder targets, and `awslabs/mcp` covers 1 server target of 12 files. Recorded with engine v0.1.8 on 2026-12-23 UTC: 24 PASS / 6 WARN / 0 FAIL, 237 findings across 30 targets.

Verdict rules (engine v0.1.8): FAIL = any critical finding, or 3 or more high findings, or 2 or more high findings with risk score 35 or higher. WARN = any high or medium finding, or risk score 15 or higher, without meeting the FAIL rule. PASS = no critical, high or medium findings, and risk score below 15.

The baseline is an offline snapshot. A live re-scan pulls the latest HEAD. The snapshot records `commit: null` for every target, so it cannot be re-run against the exact same commits.

## MCP server

Official MCP Registry ID: `io.github.formtracklabs/verifeed-skillguard`

Remote endpoint (Apify MCP, requires an Apify API token as a Bearer token):

```
https://mcp.apify.com/?tools=verifeed/verified-contact-extractor,verifeed/claim-receipt,verifeed/skill-supply-chain-guard
```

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

## Escalation

1. Free: 3 scans per IP per 24 hours at https://skillguard-live.apps.grok.bot/api/scan
2. Batch, CI, or MCP: Apify Actor https://apify.com/verifeed/skill-supply-chain-guard at $0.01 per target; first 500 targets/month free on Apify's Free plan ($5 monthly credit). Failed targets are free.
3. CI/CD & Supply-Chain Defense Kit v2.0 (GitHub Actions SARIF gate, CLI runner, policy presets): https://hammoudconsult.gumroad.com/l/verifeed-ai-automation-kit ($19 USD, 14-day money-back guarantee)

## Limitations

This is static pre-install analysis, not a runtime sandbox. It inspects files and instructions before install. It does not execute the skill or observe runtime behavior. WARN results are review hints and can include false positives. Known cases in the public baseline: `PI001` (low) on `trailofbits/skills`, a defensive blocklist regex; `SEC004` (low) on `ChromeDevTools/chrome-devtools-mcp`, the public CrUX API key; and review hints on `openai/skills`.

## Links

- Scanner: https://skillguard-live.apps.grok.bot
- Source and integrations: https://github.com/formtracklabs/verifeed-apify-integrations
- Glama connector: https://glama.ai/mcp/connectors/io.github.formtracklabs/verifeed-skillguard
