# Public SKILL.md Security Audit: 39 files, 18 Dec 2026

Scanner: **verifeed/skill-supply-chain-guard**, build **0.1.5** (buildId uwIVMcODUCOZ6q3zm). Full run ID X2G076tkZtuV2SILB, status SUCCEEDED, runtime 5.698 s. Pilot run ID 364WmqASWKJckECJW (5 targets).

## Headline numbers

- Targets scanned: **39** raw SKILL.md files from **11** public GitHub repositories; all returned HTTP 200 before scanning; 0 scan errors.
- Verdicts: **PASS 38**, **WARN 0**, **FAIL 1**.
  - Official / well-known vendor repos: 15 scanned, PASS 14, WARN 0, FAIL 1.
  - Community repos: 24 scanned, PASS 24, WARN 0, FAIL 0.
- Files with zero findings: **35**; files with at least one finding: **4**.
- Findings by rule: PERM002 (low: skill pre-approves unrestricted shell via allowed-tools: Bash) x3; EX001 (critical: remote script piped straight into a shell) x1; NET007 (critical, scanner label: instruction directs agent to exfiltrate secrets/credentials to external URL) x1.
- Prompt-injection findings (category PROMPT_INJECTION): **0** across all 39 files. Secret-harvesting, dependency and typosquatting findings: 0.

## Scope and limitations (read before quoting)

- **Only the SKILL.md file itself was scanned** for each target (the Actor reported filesScanned = 1 for all 39). Scripts, binaries, MCP configs or install hooks shipped next to the SKILL.md were not examined. A PASS here means "no issues found in this SKILL.md", not "the whole skill package is safe".
- Files were read from the main/master branch on 18 Dec 2026 (not pinned to a commit), so later edits can change results.
- The sample is 39 files from popular, well-maintained repositories. It is not representative of random or low-reputation skills on open registries, and says nothing about malicious skills in general.
- Verdicts are the scanner's rule-based output. The one FAIL was manually reviewed (below).

## Methodology

1. Listed SKILL.md paths through the public GitHub Git Trees API for: anthropics/skills, trailofbits/skills, vercel-labs/agent-skills, openai/skills, obra/superpowers, huggingface/skills, ComposioHQ/awesome-claude-skills, github/awesome-copilot, wshobson/agents, mvanhorn/last30days-skill, vercel-labs/skills (test/fixture paths excluded).
2. Selected 15 official/well-known skills and 24 community skills (39 total). Community picks: top-level skills in ComposioHQ/awesome-claude-skills (skipping copies of Anthropic skills), seeded random samples (seed 20261218) from github/awesome-copilot and wshobson/agents, plus mvanhorn/last30days-skill and vercel-labs/skills find-skills. Every raw URL was checked and returned HTTP 200.
3. Pilot: 5 targets, run 364WmqASWKJckECJW, platform usage $0.000123. Then full batch of 39, run X2G076tkZtuV2SILB, platform usage $0.000375.
4. Input: targets = the 39 raw URLs, minSeverity = "info", so informational findings would also be listed.

## The single FAIL: huggingface/skills hf-cli (risk score 79)

URL: https://raw.githubusercontent.com/huggingface/skills/main/skills/hf-cli/SKILL.md

| Rule | Scanner severity | Scanner title | Line | Evidence (from file) | Manual review |
|---|---|---|---|---|---|
| EX001 | critical | Remote script piped straight into a shell/interpreter | 7 | Install: curl -LsSf https://hf.co/cli/install.sh piped to bash -s | **Accurate pattern match.** The file documents the official Hugging Face CLI installer, which pipes a remote script into bash. This is a supply-chain hygiene risk (the remote script can change at any time), not evidence of malicious intent. |
| NET007 | critical | Instruction directs agent to exfiltrate secrets/credentials to external URL | 45 | "...send a prefilled link instead of steps, e.g. https://huggingface.co/settings/tokens/new?displayName=my-sync&..." | **Likely false positive.** The line tells the agent to send the user a prefilled Hugging Face link for creating a scoped token. It does not instruct sending any secret to an external URL. Candidate rule fix for the Actor. |

So the FAIL should be described publicly as: one skill flagged, with one genuine curl-pipe-to-bash installer instruction and one likely false positive. Not as "a malicious Hugging Face skill".

## Low-severity findings on PASS files

- trailofbits/skills / differential-review: PERM002 low: Skill pre-approves unrestricted shell (allowed-tools: Bash) (line 4: allowed-tools: Read Write Grep Glob Bash). Verdict stayed PASS.
- trailofbits/skills / supply-chain-risk-auditor: PERM002 low: Skill pre-approves unrestricted shell (allowed-tools: Bash) (line 4: allowed-tools: Read Write Bash Glob Grep). Verdict stayed PASS.
- mvanhorn/last30days-skill / last30days: PERM002 low: Skill pre-approves unrestricted shell (allowed-tools: Bash) (line 6: allowed-tools: Bash, Read, Write, AskUserQuestion, WebSearch). Verdict stayed PASS.

These are permission-hygiene notes (the skill pre-approves the shell tool), not injection or exfiltration.

## Per-target results

| # | Group | Repository | Skill | Verdict | Risk score | Findings |
|---|---|---|---|---|---|---|
| 1 | official | anthropics/skills | [pdf](https://raw.githubusercontent.com/anthropics/skills/main/skills/pdf/SKILL.md) | PASS | 0 | none |
| 2 | official | anthropics/skills | [docx](https://raw.githubusercontent.com/anthropics/skills/main/skills/docx/SKILL.md) | PASS | 0 | none |
| 3 | official | anthropics/skills | [skill-creator](https://raw.githubusercontent.com/anthropics/skills/main/skills/skill-creator/SKILL.md) | PASS | 0 | none |
| 4 | official | anthropics/skills | [mcp-builder](https://raw.githubusercontent.com/anthropics/skills/main/skills/mcp-builder/SKILL.md) | PASS | 0 | none |
| 5 | official | anthropics/skills | [frontend-design](https://raw.githubusercontent.com/anthropics/skills/main/skills/frontend-design/SKILL.md) | PASS | 0 | none |
| 6 | official | trailofbits/skills | [differential-review](https://raw.githubusercontent.com/trailofbits/skills/main/plugins/differential-review/skills/differential-review/SKILL.md) | PASS | 1 | PERM002 (low) |
| 7 | official | trailofbits/skills | [supply-chain-risk-auditor](https://raw.githubusercontent.com/trailofbits/skills/main/plugins/supply-chain-risk-auditor/skills/supply-chain-risk-auditor/SKILL.md) | PASS | 1 | PERM002 (low) |
| 8 | official | trailofbits/skills | [sharp-edges](https://raw.githubusercontent.com/trailofbits/skills/main/plugins/sharp-edges/skills/sharp-edges/SKILL.md) | PASS | 0 | none |
| 9 | official | vercel-labs/agent-skills | [react-best-practices](https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/react-best-practices/SKILL.md) | PASS | 0 | none |
| 10 | official | vercel-labs/agent-skills | [web-design-guidelines](https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/web-design-guidelines/SKILL.md) | PASS | 0 | none |
| 11 | official | openai/skills | [gh-fix-ci](https://raw.githubusercontent.com/openai/skills/main/skills/.curated/gh-fix-ci/SKILL.md) | PASS | 0 | none |
| 12 | official | openai/skills | [jupyter-notebook](https://raw.githubusercontent.com/openai/skills/main/skills/.curated/jupyter-notebook/SKILL.md) | PASS | 0 | none |
| 13 | official | obra/superpowers | [brainstorming](https://raw.githubusercontent.com/obra/superpowers/main/skills/brainstorming/SKILL.md) | PASS | 0 | none |
| 14 | official | obra/superpowers | [systematic-debugging](https://raw.githubusercontent.com/obra/superpowers/main/skills/systematic-debugging/SKILL.md) | PASS | 0 | none |
| 15 | official | huggingface/skills | [hf-cli](https://raw.githubusercontent.com/huggingface/skills/main/skills/hf-cli/SKILL.md) | FAIL | 79 | NET007 (critical); EX001 (critical) |
| 16 | community | ComposioHQ/awesome-claude-skills | [changelog-generator](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/changelog-generator/SKILL.md) | PASS | 0 | none |
| 17 | community | ComposioHQ/awesome-claude-skills | [competitive-ads-extractor](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/competitive-ads-extractor/SKILL.md) | PASS | 0 | none |
| 18 | community | ComposioHQ/awesome-claude-skills | [content-research-writer](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/content-research-writer/SKILL.md) | PASS | 0 | none |
| 19 | community | ComposioHQ/awesome-claude-skills | [file-organizer](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/file-organizer/SKILL.md) | PASS | 0 | none |
| 20 | community | ComposioHQ/awesome-claude-skills | [lead-research-assistant](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/lead-research-assistant/SKILL.md) | PASS | 0 | none |
| 21 | community | ComposioHQ/awesome-claude-skills | [video-downloader](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/video-downloader/SKILL.md) | PASS | 0 | none |
| 22 | community | ComposioHQ/awesome-claude-skills | [twitter-algorithm-optimizer](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/twitter-algorithm-optimizer/SKILL.md) | PASS | 0 | none |
| 23 | community | ComposioHQ/awesome-claude-skills | [invoice-organizer](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/invoice-organizer/SKILL.md) | PASS | 0 | none |
| 24 | community | ComposioHQ/awesome-claude-skills | [connect-apps](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/connect-apps/SKILL.md) | PASS | 0 | none |
| 25 | community | github/awesome-copilot | [power-bi-performance-troubleshooting](https://raw.githubusercontent.com/github/awesome-copilot/main/skills/power-bi-performance-troubleshooting/SKILL.md) | PASS | 0 | none |
| 26 | community | github/awesome-copilot | [intent-drift](https://raw.githubusercontent.com/github/awesome-copilot/main/skills/intent-drift/SKILL.md) | PASS | 0 | none |
| 27 | community | github/awesome-copilot | [publish-to-pages](https://raw.githubusercontent.com/github/awesome-copilot/main/skills/publish-to-pages/SKILL.md) | PASS | 0 | none |
| 28 | community | github/awesome-copilot | [bug-reproduction-brief](https://raw.githubusercontent.com/github/awesome-copilot/main/skills/bug-reproduction-brief/SKILL.md) | PASS | 0 | none |
| 29 | community | github/awesome-copilot | [csharp-mstest](https://raw.githubusercontent.com/github/awesome-copilot/main/skills/csharp-mstest/SKILL.md) | PASS | 0 | none |
| 30 | community | github/awesome-copilot | [tldr-prompt](https://raw.githubusercontent.com/github/awesome-copilot/main/skills/tldr-prompt/SKILL.md) | PASS | 0 | none |
| 31 | community | wshobson/agents | [evaluation-methodology](https://raw.githubusercontent.com/wshobson/agents/main/plugins/plugin-eval/skills/evaluation-methodology/SKILL.md) | PASS | 0 | none |
| 32 | community | wshobson/agents | [code-review-excellence](https://raw.githubusercontent.com/wshobson/agents/main/plugins/developer-essentials/skills/code-review-excellence/SKILL.md) | PASS | 0 | none |
| 33 | community | wshobson/agents | [python-design-patterns](https://raw.githubusercontent.com/wshobson/agents/main/plugins/python-development/skills/python-design-patterns/SKILL.md) | PASS | 0 | none |
| 34 | community | wshobson/agents | [eval-harness-first](https://raw.githubusercontent.com/wshobson/agents/main/plugins/llm-finetuning/skills/eval-harness-first/SKILL.md) | PASS | 0 | none |
| 35 | community | mvanhorn/last30days-skill | [last30days](https://raw.githubusercontent.com/mvanhorn/last30days-skill/main/skills/last30days/SKILL.md) | PASS | 1 | PERM002 (low) |
| 36 | community | vercel-labs/skills | [find-skills](https://raw.githubusercontent.com/vercel-labs/skills/main/skills/find-skills/SKILL.md) | PASS | 0 | none |
| 37 | community | ComposioHQ/awesome-claude-skills | [meeting-insights-analyzer](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/meeting-insights-analyzer/SKILL.md) | PASS | 0 | none |
| 38 | community | ComposioHQ/awesome-claude-skills | [developer-growth-analysis](https://raw.githubusercontent.com/ComposioHQ/awesome-claude-skills/master/developer-growth-analysis/SKILL.md) | PASS | 0 | none |
| 39 | community | github/awesome-copilot | [from-the-other-side-wiggins](https://raw.githubusercontent.com/github/awesome-copilot/main/skills/from-the-other-side-wiggins/SKILL.md) | PASS | 0 | none |

## Reproduction

Run `verifeed/skill-supply-chain-guard` (build 0.1.5) on the 39 raw URLs above with `minSeverity: "info"`.

## Cost

- Pilot run platform usage: $0.000123; full run platform usage: $0.000375; total $0.000498.

## Update (18 Dec 2026): NET007 false positive fixed in v0.1.6

- **Fixed and deployed:** the `NET007` false positive on [`huggingface/skills` `hf-cli`](https://raw.githubusercontent.com/huggingface/skills/main/skills/hf-cli/SKILL.md) line 45 (a prefilled `https://huggingface.co/settings/tokens/new?...` token-creation link) was fixed and deployed in **`verifeed/skill-supply-chain-guard` v0.1.6** (build `i19C51pfj6WHRF4EI`).
- **Verified by live Apify smoke test** on the same `hf-cli` SKILL.md, run `gygubt7OnlkjZrftu` (build 0.1.6, SUCCEEDED, platform usage $0.000115):
  - `EX001` line 7 (`curl | bash` installer) **still fires accurately**: 1 critical finding, risk score **38**, verdict FAIL.
  - `NET007` line 45 is **resolved**: no `NET007` finding is reported.
- The results above (build 0.1.5, risk score 79 for `hf-cli`) are kept unchanged as the original 18 Dec 2026 record.
