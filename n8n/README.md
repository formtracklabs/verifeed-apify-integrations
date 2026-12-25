# n8n templates for Verifeed Apify Actors

Three Creator-ready workflows for **n8n**. Each one uses only built-in nodes, keeps the Apify API token in a **Bearer Auth** credential (`httpBearerAuth`), and follows the same node versions as `verified-contact-extractor-n8n-workflow.json` so it imports into n8n 2.50.15. No token, secret, or email address is stored in the workflow JSON.

| Workflow | Import file | Actor | Price |
|---|---|---|---|
| Citation and claim-support receipts | [`claim-receipt-n8n-workflow.json`](./claim-receipt-n8n-workflow.json) | [verifeed/claim-receipt](https://apify.com/verifeed/claim-receipt) | $0.01 per definitive verdict |
| Weekly skill and MCP audit | [`skill-supply-chain-guard-n8n-workflow.json`](./skill-supply-chain-guard-n8n-workflow.json) | [verifeed/skill-supply-chain-guard](https://apify.com/verifeed/skill-supply-chain-guard) | $0.01 per target scanned |
| DNS/MX-verified B2B contacts | [`verified-contact-extractor-n8n-workflow.json`](./verified-contact-extractor-n8n-workflow.json) | [verifeed/verified-contact-extractor](https://apify.com/verifeed/verified-contact-extractor) | $0.002 per domain with an email or phone |

Shared rules for all three:

- **Apify credential:** on the HTTP Request node, create a **Bearer Auth** credential and paste the token from Apify Console, then Settings, then API & Integrations. The token is never written into the URL, a header value, or this repository.
- **Google Sheet:** replace `YOUR_GOOGLE_SHEET_ID` in the **Workflow Settings** node (Edit Fields). The ID is the long string in the sheet URL.
- **Synchronous limit:** Apify's run-sync endpoint returns within about 300 seconds. Do not enable retry on the Apify node. A second call can charge the same claims or targets again.
- **Slack is optional:** connect a Slack credential on **Optional Slack Alert**, or disconnect that node. A Slack error does not roll back the Google Sheet write.

Node versions, matching the contact-extractor template: Manual Trigger 1, Schedule Trigger 1.2, Edit Fields (Set) 3.4, Google Sheets 4.5, Code 2, HTTP Request 4.2, If 2.2, Slack 2.2, Sticky Note 1.

## Claim Receipt

Import [`claim-receipt-n8n-workflow.json`](./claim-receipt-n8n-workflow.json). It reads claims and cited URLs from Google Sheets, checks each claim against the live page (HTML, PDF, or JavaScript-rendered) with [verifeed/claim-receipt](https://apify.com/verifeed/claim-receipt), and writes a SHA-256 receipt per claim.

```
Manual Trigger
  -> Workflow Settings
  -> Read Claims
  -> Build Claims Batch
  -> Run Claim Receipt (Apify)
  -> Format Receipts
       -> Save Claim Receipts
       -> Claims Needing Review?  (verdict !== SUPPORTED)
            -> Optional Slack Alert
```

The Actor fetches each URL once, even when several claims cite it, and echoes the `id` you send. **Build Claims Batch** keeps a sheet `id` when one is present and otherwise assigns a stable id from the claim text and URL, so two claims on the same page stay distinct and a re-run updates the same row.

### Verified 60-claim benchmark (build 0.2.2)

| Metric | Result |
|---|---|
| Strict accuracy | **60/60 (100%)** |
| False `SUPPORTED` | **0/20** |
| SHA-256 receipts intact | **60/60** |
| Current release | **0.2.4** |
| Price | **$0.01 per claim** for a definitive verdict. `REQUIRES_HUMAN_JUDGMENT`, `BLOCKED_OR_UNFETCHABLE`, and `INVALID_INPUT` are free |

The 60-claim run finished in 43.8 s. Keep one synchronous run near that size. `maxClaims` defaults to 100 and refuses a larger sheet instead of silently dropping rows.

### Setup

1. **Import** the JSON: n8n, then Workflows, then Import from File.
2. **Prepare the Google Sheet** with two tabs:
   - `Claims`
   - `Claim Receipts` (headers in the output table below)
3. **Workflow Settings:** replace `YOUR_GOOGLE_SHEET_ID`. Defaults: `failRunOnVerdict` `NONE`, `includePageExcerpt` true, `timeoutSecs` 15 (range 3-120), `maxClaims` 100, `slackChannel` `#claim-review`.
4. **Google Sheets credential** on **Read Claims** and **Save Claim Receipts**.
5. **Bearer Auth credential** on **Run Claim Receipt (Apify)**.
6. **Slack credential** on **Optional Slack Alert**, or disconnect that node. Leave `failRunOnVerdict` at `NONE` so every receipt is returned; Slack is the review gate.
7. **Execute workflow** and check the Claim Receipts tab.

### Input

Sheet columns on the `Claims` tab:

| Column | Required | Notes |
|---|---|---|
| `id` | No | Reused on the next run. Blank ids are filled with a stable id before the Actor call. |
| `claim` | Yes | The sentence to check. |
| `url` | Yes | The cited page. `URL` is also accepted. |

Actor body sent to `POST https://api.apify.com/v2/acts/verifeed~claim-receipt/run-sync-get-dataset-items`:

| Field | Default | Notes |
|---|---|---|
| `claims` | one `{ id, claim, url }` per sheet row | Several claims may share a URL. The id keeps them apart. |
| `failRunOnVerdict` | `NONE` | Also `DEAD_LINK`, `CONTRADICTED`, or `UNSUPPORTED`. `NONE` returns every receipt. |
| `includePageExcerpt` | `true` | |
| `timeoutSecs` | `15` | Per-URL fetch timeout, 3-120. |
| `maxClaims` | `100` | Safety cap, 1-1000. The sheet must fit under it. |

### Output

**Save Claim Receipts** uses **Append or Update Row**, matched on `id`.

| Column | Notes |
|---|---|
| `id` | Echoed claim id. Match key. |
| `claim` | Claim text. |
| `url` | Cited URL. |
| `verdict` | `SUPPORTED`, `PARTIAL`, `REQUIRES_HUMAN_JUDGMENT`, `CONTRADICTED`, `UNSUPPORTED`, `DEAD_LINK`, `BLOCKED_OR_UNFETCHABLE`, `INVALID_INPUT`. |
| `confidence` | `high`, `medium`, or `low`. |
| `matchScore` | 0-100. |
| `evidenceSnippet` | Passage from the source. |
| `receiptSha256` | Tamper-evident receipt. Falls back to `receiptHash` when the Actor uses that field name. |
| `sourceTextHash` | Hash of the fetched text. Falls back to `pageTextSha256`. |
| `httpStatus` | HTTP status, when the page was fetched. |
| `blockReason` | Why a page was not judged, when blocked. |
| `notes` | Actor notes, joined into one cell. |
| `fetchedAt` | Timestamp of the fetch. |

`Claims Needing Review?` is true when `verdict !== SUPPORTED`. Those rows are posted to `slackChannel`. `SUPPORTED` rows are saved and not alerted.

### Actor and examples

- **Apify Store:** https://apify.com/verifeed/claim-receipt
- **AI agent fact-check example:** https://apify.com/verifeed/claim-receipt/examples/ai-agent-fact-check-citation-verifier
- **PDF policy and compliance example:** https://apify.com/verifeed/claim-receipt/examples/pdf-policy-compliance-claim-verifier

## Skill Supply-Chain Guard

Import [`skill-supply-chain-guard-n8n-workflow.json`](./skill-supply-chain-guard-n8n-workflow.json). Every Monday at 09:00 in the workflow timezone, and whenever you run it by hand, it scans the target list with [verifeed/skill-supply-chain-guard](https://apify.com/verifeed/skill-supply-chain-guard) and appends one audit row per target.

```
Weekly Schedule Trigger (Monday 09:00)  \
                                         -> Workflow Settings
Manual Trigger                          /

  -> Parse & Split Targets
  -> Collect Batch
  -> Run Skill Supply-Chain Guard (Apify)
  -> Format Audit Results
       -> Log Audit Results
       -> High-Risk Targets?
            -> Optional Slack Alert
```

`highRisk` is true when `riskScore >= riskThreshold` (default 40), or the verdict is `FAIL` or `ERROR`.

The `targets` field ships as comments only, so importing and executing does not call Apify until you add a real target. Lines starting with `#` are ignored.

### Public benchmark (Verifeed SkillGuard engine v0.1.8, recorded 2026-12-23 UTC)

| Item | Result |
|---|---|
| Scope | **27 distinct GitHub repos (30 scan targets)**, **6,901** files scanned |
| Verdicts | **24 PASS / 6 WARN / 0 FAIL**, 237 findings |
| Engine | **v0.1.8** |
| Price | **$0.01 per target**; first 500 targets/month free on Apify's Free plan ($5 monthly credit). Targets that fail to load are free |

WARN results are review hints, not confirmed malware, and include known false positives (`PI001` on `trailofbits/skills`, `SEC004` on `ChromeDevTools/chrome-devtools-mcp`).

### Setup

1. **Import** the JSON.
2. **Prepare the Google Sheet** with a tab `Skill Audit Log` and the header row in the output table below.
3. **Workflow Settings:**
   - `targets`: one repo, sub-folder, or raw file URL per line (`owner/repo` is accepted). Delete the `#` on an example line or paste your own list.
   - `riskThreshold`: `40`
   - `minSeverity`: `low` (`info`, `low`, `medium`, `high`, or `critical`)
   - `failRunOn`: `NONE` (`WARN` or `FAIL` turn the Actor run into a failing CI gate; leave `NONE` so every row comes back)
   - `spreadsheetId`: your Google Sheet ID
   - `outputSheetName`: `Skill Audit Log`
   - `slackChannel`: `#skill-audit`
4. **Google Sheets credential** on **Log Audit Results**.
5. **Bearer Auth credential** on **Run Skill Supply-Chain Guard (Apify)**.
6. **Slack credential** on **Optional Slack Alert**, or disconnect that node.
7. **Publish** the workflow so the Monday schedule runs. **Execute workflow** runs one audit now.

At most 100 targets per run. A typical repository takes a few seconds.

### Input

There is no input sheet. Targets live in **Workflow Settings**.

Actor body sent to `POST https://api.apify.com/v2/acts/verifeed~skill-supply-chain-guard/run-sync-get-dataset-items`:

| Field | Default | Notes |
|---|---|---|
| `targets` | the uncommented lines | GitHub repo, sub-folder, blob URL, or raw file URL. Duplicates are dropped. |
| `minSeverity` | `low` | Findings below this are counted in the score and omitted from `findings`. |
| `failRunOn` | `NONE` | Also `WARN` or `FAIL`. |

### Output

**Log Audit Results** uses **Append Row**, so each weekly run adds history instead of overwriting the last scan.

| Column | Notes |
|---|---|
| `target` | Repo, folder, or file that was scanned. |
| `targetType` | Actor classification of that target. |
| `verdict` | `PASS`, `WARN`, `FAIL`, or `ERROR`. |
| `riskScore` | 0-100. Blank when the Actor returns no score (typical for `ERROR`). |
| `highRisk` | True when `riskScore >= riskThreshold`, or the verdict is `FAIL` or `ERROR`. |
| `severitySummary` | Actor summary string, such as `C0 H1 M0 L0`. |
| `severityCounts` | JSON object with `critical`, `high`, `medium`, and `low`. |
| `severityCritical` | Count of critical findings. |
| `severityHigh` | Count of high findings. |
| `severityMedium` | Count of medium findings. |
| `severityLow` | Count of low findings. |
| `topIssue` | Highest-severity finding, when there is one. |
| `filesScanned` | Files the Actor read. |
| `findings` | JSON list of findings. Cells over 45,000 characters are stored as a truncated preview. |
| `commit` | Commit id when the Actor returns one (`commit`, or `inventory.commit`). |
| `error` | Load or scan error. `ERROR` rows are not charged. |
| `scannedAt` | Timestamp of the scan. |

`High-Risk Targets?` posts `highRisk` rows to `slackChannel`. `PASS` and `WARN` under the threshold are logged only.

### Actor and examples

- **Apify Store:** https://apify.com/verifeed/skill-supply-chain-guard
- **MCP server scanner example:** https://apify.com/verifeed/skill-supply-chain-guard/examples/mcp-server-security-scanner
- **AI agent skill audit example:** https://apify.com/verifeed/skill-supply-chain-guard/examples/ai-agent-skill-audit

## Verified B2B contacts

Import [`verified-contact-extractor-n8n-workflow.json`](./verified-contact-extractor-n8n-workflow.json) to turn a Google Sheet of company domains into DNS/MX-verified B2B emails, company LinkedIn URLs, SPF/DMARC signals, and source URLs using [verifeed/verified-contact-extractor](https://apify.com/verifeed/verified-contact-extractor).

```
Manual Trigger
  -> Workflow Settings
  -> Read Company Domains
  -> Batch Domains Array
  -> Run Verified Contact Extractor (Apify)
  -> Keep MX-Verified Emails
  -> Save Verified Leads
```

The Actor reads the homepage, contact, `/impressum`, and legal pages plus linked PDFs, decodes Cloudflare-protected and ROT13/TYPO3-obfuscated emails, and records the source URL of every contact. MX checks are domain-level (MX/SPF/DMARC). There is no SMTP mailbox probing.

### Verified 200-domain benchmark (US and EU B2B)

| Metric | Verified result |
|---|---|
| Domains returning contacts (`OK`) | **172 / 200 (86.0%)** |
| MX-verified email rate | **752 / 754 (99.73%)** |
| Emails from `/impressum` and linked PDFs | **139** `/impressum`, **119** PDFs |
| Obfuscated emails decoded | **68** Cloudflare `data-cfemail`, **37** ROT13/base64/TYPO3 |
| Apify platform compute (200 domains) | **$0.031 total** (about $0.0156 / 100 domains) |
| Fair billing | **$0.00 charged** on dead, WAF/CAPTCHA-blocked, timed-out, or social-only domains ($0.002 per domain with a verified email or phone) |

### Setup

1. **Import** the JSON.
2. **Prepare the Google Sheet:**
   - `Domains` with the header `domain` (one domain or URL per row). A `website` or `url` column also works.
   - `Verified Leads` with the header row in the output table below.
3. **Workflow Settings:** replace `YOUR_GOOGLE_SHEET_ID`. The same node holds `inputSheetName` (`Domains`), `outputSheetName` (`Verified Leads`), `maxPagesPerDomain` (default 6), and `maxPdfsPerDomain` (default 2).
4. **Google Sheets credential** on **Read Company Domains** and **Save Verified Leads**.
5. **Bearer Auth credential** on **Run Verified Contact Extractor (Apify)**. The workflow does not read `$env.APIFY_API_TOKEN`.
6. **Execute workflow.** The filter keeps `mx_verified` and `mx_verified_role` emails. Switch `startsWith` to `equals` and `mx_verified` if you want personal addresses only.

### Input

| Column | Required | Notes |
|---|---|---|
| `domain` | Yes | Domain or URL. `website` and `url` are also read. |

Actor body:

| Field | Value |
|---|---|
| `urls` | Unique domains from the sheet, one batch |
| `outputMode` | `per_contact` |
| `verifyEmails` | `true` |
| `maxPagesPerDomain` | From Workflow Settings (default 6) |
| `maxPdfsPerDomain` | From Workflow Settings (default 2) |
| `useBrowserFallback` | `true` |
| `respectRobotsTxt` | `true` |
| `concurrency` | `4` |

### Output

**Save Verified Leads** uses **Append or Update Row**, matched on `email`. The same email found on two domains is saved once.

| Column | Notes |
|---|---|
| `domain` | Company domain. |
| `companyName` | Name taken from the site. |
| `email` | MX-verified address. Match key. |
| `deliverabilityStatus` | `mx_verified` or `mx_verified_role` after the filter. |
| `isPersonal` | Personal versus role address. |
| `role` | Role inferred for the address. |
| `mxHost` | MX host. |
| `hasSpf` | SPF present. |
| `hasDmarc` | DMARC present. |
| `companyLinkedin` | Company LinkedIn URL. |
| `sourceUrl` | Page or PDF where the contact was found. |
| `sourceType` | Where on the site it was found. |

Phones and emails without MX are dropped before the sheet write.

### Larger lists

The 200-domain benchmark took 555.8 s, past the synchronous limit. Keep one run to roughly 80 domains or fewer and split larger lists.

### Actor and examples

- **Apify Store:** https://apify.com/verifeed/verified-contact-extractor
- **B2B example:** https://apify.com/verifeed/verified-contact-extractor/examples/b2b-verified-email-extractor
- **EU `/impressum` and PDF example:** https://apify.com/verifeed/verified-contact-extractor/examples/eu-impressum-pdf-contact-extractor
