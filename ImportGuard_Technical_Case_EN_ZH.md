# Catch spreadsheet import errors before they become ledger errors
> VITAJU ImportGuard · Finance & ERP data-import preflight · Technical concept preview

## The problem

A CSV export can look perfectly normal even when two rows share an invoice reference, a date is impossible, or a text field looks like a spreadsheet formula. Once this data reaches an ERP, finance teams may have to reconcile duplicate entries or fix incomplete records.

An import *preflight* provides a distinct review step before committing data. It reports where a potential issue occurs and what to verify, without silently changing records. The important design principle is that not every unusual value is invalid: a supported credit or refund may legitimately be negative.

## Four synthetic examples

| Example | Illustrative input | Expected illustration |
| --- | --- | --- |
| Duplicate invoice | Row 1 and row 3 contain `INV-1001` | Review both rows; don't automatically delete either. |
| Formula-like identifier | Row 2 contains the literal `=1+1` | Treat it as untrusted text; don't evaluate it. |
| Invalid fields | `2026-02-30`, `12..50`, `US` | Verify original date, exact amount and currency code. |
| Negative refund | `REF-4001`, amount `-250.00 USD` | A valid negative refund is permitted by this fictional policy. |

All records are fictional. The examples do not demonstrate a live API call or real customer data.

## A safer review flow

1. Set the expected schema, identifier uniqueness, date/decimal rules and permitted currency values.
2. Run preflight before posting to the ERP.
3. Review diagnostics by row and field. Verify ambiguous references and formula-like content, rather than silently repairing them.
4. Correct the underlying records according to your own approval process; then re-check. Keep the original untouched.
5. Treat a clear preflight report as one input to review, not a guarantee that posting is authorized.

## Interactive concept and feedback

The accompanying standalone HTML illustrates the four preset cases. It accepts **no input or uploads** and uses fixed example outcomes; it neither calls ImportGuard nor exposes its core implementation. Open it locally, select a case, and run the illustrative check.

View the public documentation: [ImportGuard preview](https://github.com/VITAJU-Nick/importguard-preview).

Which review rule would help your workflow most? If you have feedback, [open a GitHub issue](https://github.com/VITAJU-Nick/importguard-preview/issues). Please only use fictional examples. Never post actual customer data, secrets, invoices or payment information.

**Availability:** documentation and fixed-data concept preview only. No hosted API, production access, pricing, subscription, or commercial-readiness claim. This is not accounting advice, compliance certification, an automatic reconciliation service, or payment authorization.

---

## 繁體中文｜匯入之前，先找出資料風險

財務 CSV 看起來格式整齊，不代表資料一定可以安全匯入。重複發票、無效日期、錯誤金額格式，或看似公式的欄位，都可能讓 ERP 後續的核對成本增加。

本示意使用四個合成案例：重複發票、可疑公式、日期／金額／幣別異常，以及合法的負數退款。顯示問題位置和人工複核方向，不將所有負數一律判為錯誤。

操作方式：下載並以瀏覽器開啟同附 HTML，選擇案例、執行示意檢查、查看欄位標示，最後可重置。每次結果皆是固定示意，沒有實際 API 連線，也不允許上傳或輸入檔案。正式 API 尚未開放，核心程式不公開。

歡迎透過 [GitHub Issues](https://github.com/VITAJU-Nick/importguard-preview/issues) 分享希望支援的檢查規則，請勿提供真實個資、商業機密或付款資料。

