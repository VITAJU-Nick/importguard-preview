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
