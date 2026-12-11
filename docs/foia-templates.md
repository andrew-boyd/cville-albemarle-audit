# FOIA Request Templates

Use a fixed end date (ideally the last completed monthly statement period) so totals reconcile cleanly. Replace all `[BRACKETED]` placeholders before sending.

---

## 1. Wave 1 Template (General — City of Charlottesville / CCS / Regional Authorities)

```text
Subject: Virginia FOIA request — purchasing-card policies and transaction records

Dear FOIA Officer:

Under the Virginia Freedom of Information Act, I request the following
existing records for [PUBLIC BODY]. I am a Virginia citizen. My name and
legal address are provided below.

1. Purchasing-card and government-credit-card policies effective at any
time from January 1, 2025 through [END DATE], including amendments and
departmental supplements governing purchase limits, approvals, split
purchases, prohibited uses, reconciliation, and exceptions. Electronic
copies or links are preferred.

2. Existing electronic transaction records for all covered card programs
with posting dates from January 1, 2025 through [END DATE], including
purchases, credits, refunds, reversals, and fees.

Please include the following fields where maintained:
- Transaction/reference ID and existing non-sensitive card identifier
- Cardholder name
- Public body/entity, department, school, fund, and cost center
- Transaction date, posting date, and statement period
- Merchant name, merchant identifier, city, state, and MCC
- Transaction amount, currency, and debit/credit or transaction type
- GL/account codes, allocation amounts, and existing descriptions
- Business-purpose/memo fields
- Existing invoice, purchase-order, reconciliation, and approval references

CSV or XLSX is preferred where regularly used. Separate existing exports
with their existing linking fields are acceptable. Please identify an
available alternative if these formats are unavailable. I am not asking
you to create new descriptive fields or a new combined analytical report.

Please also provide any existing data dictionary or report documentation
for the supplied exports.

I exclude account numbers, routing information, authentication credentials,
and legally protected student or other personal identifiers from my request.
Please preserve the remaining nonexempt portions under Va. Code § 2.2-3704.01
and identify the legal grounds for any withholding.

I am not requesting receipts, monthly statements, or emails in this request.

Please provide an advance cost estimate. I request a breakdown by task,
staff time/rate, and other charges. Do not incur charges exceeding $50
without my written authorization. If the anticipated cost exceeds that
amount, please identify lower-cost existing reports or narrower options.

Please identify any requested records held by another public body, if known.

[FULL NAME]
[VIRGINIA LEGAL ADDRESS]
[EMAIL]
[OPTIONAL PHONE]
```

---

## 2. Albemarle County & ACPS Coordination Clause

Because Albemarle County's Finance Department administers procurement for both the county government and ACPS and runs the county P-card program ([Finance Department](https://www.albemarle.org/government/finance)), add this paragraph right after Item 2 when filing with Albemarle County (`jdouglas@albemarle.org`) and/or ACPS (`FOIArequest@k12albemarle.org`):

```text
Because Albemarle County Finance administers procurement and purchasing cards
for both Albemarle County and Albemarle County Public Schools, please confirm
before incurring charges whether a single export covers both entities (with an
entity/fund identifier distinguishing County vs. ACPS transactions) and which
FOIA officer will coordinate production, so that duplicate search and export
charges are avoided.
```

---

## 3. Optional Separately Priced Item: Accounts Payable / Checkbook Ledger

To audit non-card vendor spending and cross-check P-card vendor exclusivity without inflating Wave 1's base estimate, either submit this as a separate request or append it as Item 3 with explicit separate pricing:

```text
3. (Please price separately from Items 1 and 2) An existing electronic export
(CSV or XLSX) of Accounts Payable / vendor payment disbursements from
January 1, 2025 through [END DATE], including payment date, payment/check/ACH
reference ID, vendor name and vendor ID, payment amount, entity/department/fund,
GL account code and description, and invoice/PO reference where maintained.
```

---

## 4. Wave 2 Targeted Follow-Up Checklist

Only after completing Wave 1 data validation and public-record checks, submit a narrow Wave 2 request scoped strictly to your top flagged leads (plus a small random baseline sample):

* **Itemized receipts & invoices** for specific `transaction_id` values and posting dates.
* **Monthly cardholder statements & supervisor approval/reconciliation logs** for only the flagged statement periods.
* **Vendor onboarding / W-9-exempted registration details, contracts, or sole-source justifications** for unexplained exclusive vendors.
* **Narrow email threads** scoped to specific non-counsel custodians, vendor email domains/names, and tight date ranges (minimizing privilege review under `Va. Code § 2.2-3705.1(2)–(3)`).
* **Conflict-of-interest disclosures or recusals** where a documented relationship lead exists.
