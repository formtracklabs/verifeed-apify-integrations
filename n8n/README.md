# n8n Template: B2B Website Contact & DNS/MX-Verified Email Extractor

Import `verified-contact-extractor-n8n-workflow.json` into **n8n** to turn a Google Sheet of company domains into a clean sheet of **DNS/MX-verified B2B emails**, company LinkedIn URLs, SPF/DMARC signals, and exact source URLs using [verifeed/verified-contact-extractor](https://apify.com/verifeed/verified-contact-extractor) on Apify.

The template uses only built-in n8n nodes (Manual Trigger, Edit Fields, Google Sheets, Code, HTTP Request, Filter, plus sticky-note guides) and was checked to import cleanly into n8n 2.50.15.

## Verified 200-Domain Benchmark (US & EU B2B Companies)

| Metric | Verified Result |
|---|---|
| **Domains returning contacts (`OK`)** | **172 / 200 (86.0%)** |
| **MX-verified email rate** | **752 / 754 (99.73%)** (DNS/MX/SPF/DMARC — no SMTP mailbox probing) |
| **Emails from `/impressum` & linked PDFs** | **139** `/impressum` · **119** PDFs |
| **Obfuscated emails decoded** | **68** Cloudflare `data-cfemail` · **37** ROT13/base64/TYPO3 |
| **Apify platform compute (200 domains)** | **$0.031 total** (~$0.0156 / 100 domains) |
| **Fair billing** | **$0.00 charged** on dead, WAF/CAPTCHA-blocked, timed-out, or social-only domains ($0.002/domain with verified emails or phones) |

## Setup in n8n

1. **Import workflow:** In n8n, open **Workflows → Import from File** and select `verified-contact-extractor-n8n-workflow.json`.
2. **Prepare the Google Sheet:** create two tabs:
   - `Domains` with the header `domain` (one domain or URL per row);
   - `Verified Leads` with the header row `domain, companyName, email, deliverabilityStatus, isPersonal, role, mxHost, hasSpf, hasDmarc, companyLinkedin, sourceUrl, sourceType`.
3. **Workflow Settings:** open the **Workflow Settings** node and replace `YOUR_GOOGLE_SHEET_ID` with your spreadsheet ID. The same node holds the tab names (`inputSheetName`, `outputSheetName`) and crawl depth (`maxPagesPerDomain`, default 6; `maxPdfsPerDomain`, default 2).
4. **Google Sheets credential:** connect your Google Sheets account on **Read Company Domains** and **Save Verified Leads**.
5. **Apify credential (Bearer Auth):** open **Run Verified Contact Extractor (Apify)**, create a **Bearer Auth** credential, and paste your Apify API token (Apify Console → Settings → API & Integrations). The workflow no longer reads `$env.APIFY_API_TOKEN`, and the token is never stored in the workflow JSON, URL, or headers.
6. **Run:** Click **Execute workflow**. The filter keeps `mx_verified` and `mx_verified_role` emails by default (switch `startsWith` to `equals` `mx_verified` if you want personal addresses only).

## Deduplication

**Save Verified Leads** uses Google Sheets **Append or Update Row**, matched on the `email` column. Running the workflow again updates existing rows instead of adding duplicate emails. The same email found on two different domains is saved once.

## Larger lists

Apify's synchronous run endpoint returns results within about 300 seconds. The benchmark processed 200 domains in 555.8 s, so keep one run to roughly 80 domains or fewer and split larger lists.

## Actor & Public Examples

- **Apify Store:** https://apify.com/verifeed/verified-contact-extractor
- **B2B Example:** https://apify.com/verifeed/verified-contact-extractor/examples/b2b-verified-email-extractor
- **EU `/impressum` & PDF Example:** https://apify.com/verifeed/verified-contact-extractor/examples/eu-impressum-pdf-contact-extractor
