# n8n Template: B2B Website Contact & DNS/MX-Verified Email Extractor

Import `verified-contact-extractor-n8n-workflow.json` into **n8n** to turn a Google Sheet of company domains into a clean sheet of **DNS/MX-verified B2B emails**, company LinkedIn URLs, SPF/DMARC signals, and exact source URLs using [verifeed/verified-contact-extractor](https://apify.com/verifeed/verified-contact-extractor) on Apify.

## Verified 200-Domain Benchmark (US & EU B2B Companies)

| Metric | Verified Result |
|---|---|
| **Domains returning contacts (`OK`)** | **172 / 200 (86.0%)** |
| **MX-verified email rate** | **752 / 754 (99.73%)** (DNS/MX/SPF/DMARC — no SMTP mailbox probing) |
| **Emails from `/impressum` & linked PDFs** | **139** `/impressum` · **119** PDFs |
| **Obfuscated emails decoded** | **68** Cloudflare `data-cfemail` · **37** ROT13/base64/TYPO3 |
| **Apify platform compute (200 domains)** | **$0.031 total** (~$0.0156 / 100 domains) |
| **Fair billing** | **$0.00 charged** on dead, WAF/CAPTCHA-blocked, timed-out, or social-only domains ($0.002/domain with verified emails or phones) |

## 3-Step Setup in n8n

1. **Import workflow:** In n8n, open **Workflows → Import from File** and select `verified-contact-extractor-n8n-workflow.json`.
2. **Set credentials:**
   - Connect your **Google Sheets** account on the two Sheets nodes and replace `YOUR_GOOGLE_SHEET_ID` with your spreadsheet ID (create two tabs: `Domains` with a `domain` column, and `Verified Leads`).
   - Add `APIFY_API_TOKEN` to your n8n environment variables (or replace `Bearer {{ $env.APIFY_API_TOKEN }}` in the HTTP Request node with an n8n Header Auth credential).
3. **Run:** Click **Execute Workflow**. The filter keeps `mx_verified` and `mx_verified_role` emails by default (switch `startsWith` to `equals` `mx_verified` if you want personal addresses only).

## Actor & Public Examples

- **Apify Store:** https://apify.com/verifeed/verified-contact-extractor
- **B2B Example:** https://apify.com/verifeed/verified-contact-extractor/examples/b2b-verified-email-extractor
- **EU `/impressum` & PDF Example:** https://apify.com/verifeed/verified-contact-extractor/examples/eu-impressum-pdf-contact-extractor
