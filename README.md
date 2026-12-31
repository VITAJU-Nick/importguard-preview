# VITAJU ImportGuard — FinancePilot public preview

**Documentation preview only. Not a live or downloadable API service.** The examples describe a privately tested local candidate; no endpoint, subscription, credentials, payment or production service is available from this repository.

## Why ImportGuard?

ImportGuard is designed for finance teams and developers who need to inspect CSV or JSON exports before importing them into an ERP or reviewing transactions against a second statement. It gives structured, deterministic diagnostics without changing the supplied data or authorizing payment.

- Validate document structure, required fields, calendar dates, exact monetary values, duplicated identifiers and suspicious spreadsheet formula patterns.
- Reconcile two explicitly mapped documents by exact, unique reference. Identify amount, currency, date or counterparty differences; ambiguous references remain for manual review.
- Preserve leading-zero identifiers and avoid silent decimal rounding, fuzzy matches, currency conversion or automatic postings.
- Return row and field positions, diagnostic codes and repair hints. Default diagnostic responses avoid echoing source values.

These are demonstrated local candidate capabilities, not a claim of compliance or live service availability. The intended workflow is preflight and manual review, not a replacement for accounting software.

## Preview examples

| File | What it demonstrates |
|---|---|
| [Validate request](validate-request.json) / [response](validate-response.json) | Invalid calendar date in row 2, field 4; `ISSUES_FOUND` |
| [Reconcile request](reconcile-request.json) / [response](reconcile-response.json) | Same reference and currency, different exact total; `DIFFERENCES_FOUND`; no automatic modification |
| [Illustrative API contract](openapi-preview.json) | Selected request and response shapes. The reserved placeholder domain is intentionally non-operational. |

All examples use invented identifiers and amounts. Result examples were captured from the private local implementation with synthetic input. The date and amount differences were specified before the actual local request; neither is a customer transaction.

The request document explicitly contains a `format` and string `data` (CSV text or serialized JSON rows). Use exact column names or explicit mappings; never infer business meaning from unfamiliar headers. Money in JSON is a decimal **string**, not a binary floating-point number. A validation or reconciliation response can have HTTP 200 while requiring review: always inspect its status and diagnostic codes.

Diagnostics count individual findings, not necessarily unique rows. Reconciliation groups are exact reference groups, not transactions proven paid. A warning is not proof of fraud or duplicate payment.

## Current boundaries

- Demonstrated local limit: up to 2,000 rows and 256 KiB of UTF-8 document data per source, with a bounded result detail list. Complete matching groups are required for meaningful comparison.
- No OCR/PDF import, external account access, automatic bank reconciliation, payment, posting, FX conversion, legal or tax certification.
- Does not determine source authenticity, complete coverage, all duplicate payments, all formula-injection cases, or spreadsheet export safety. Ambiguous/refund/split/offset cases need human judgment.
- No public tenant, production authentication/billing, uptime, pricing, customer outcomes, paid service or commercial launch has been established. No service-level guarantee.
- Source code and deployment files are not included. No license to the private implementation is granted.

## Feedback

If issues are enabled, suggestions about document structure, diagnostic clarity, and reconciliation workflow are welcome. Use only invented, non-identifying examples. **Do not post customer records, actual invoices, statements, personal information, credentials or confidential business details.** This preview is not a support channel for real financial data and does not guarantee a response time.

See [NOTICE](NOTICE.md) for use and availability terms.


## VITAJU product catalogue and current feedback

- [Explore all twelve VITAJU Guard previews](https://github.com/VITAJU-Nick/VITAJU-Nick#vitaju--guard-series).
- [Read the existing synthetic example](validate-request.json). This is a documentation illustration, not a live API or customer result.
- [Share workflow feedback or documentation issues](https://github.com/VITAJU-Nick/importguard-preview/issues). This is the current GitHub feedback route, superseding any earlier proposed or conditional route above.

Feedback is voluntary: tell us what workflow you would want to review and what outcome would help. Use invented examples only; never share customer records, private configurations, credentials or personal information.

## Safe one-minute walkthrough | 安全體驗範例

No endpoint, account, upload, payment or real data. Compare the invented CSV-shaped illustration below with the existing synthetic JSON request and saved illustrative response. This CSV illustration is not a newly executed test.

```csv
record_id,reference_id,counterparty_id,date,currency,kind,total,net,tax
demo-claim-001,DEMO-REF-001,demo-supplier-001,2026-11-15,USD,charge,105.00,100.00,5.00
demo-claim-002,DEMO-REF-002,demo-supplier-001,2026-02-30,USD,charge,105.00,100.00,5.00
```

1. Find the impossible date (February 30) in row 2.
2. Compare [saved request](validate-request.json) with [saved response](validate-response.json); read the row-level date diagnostic.
3. Explore the separately documented [reconciliation input](reconcile-request.json) and [output](reconcile-response.json).
4. Share what would help your workflow using the GitHub Issues link above, without sharing workplace documents.

This is a synthetic, read-only demonstration. It is not a public live service and does not prove production readiness.
