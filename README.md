# Charlottesville & Albemarle Public Spending Audit

A practical playbook for requesting, auditing, and verifying local government Purchasing Card (P-Card) spending in the **City of Charlottesville** and **Albemarle County** using the Virginia Freedom of Information Act (VFOIA).

## Strategy: Two Waves

1. **Wave 1 — Raw Data & Policy:** Request only the P-Card policy manual (PDF) and the raw transaction ledger (CSV/XLSX). **Do not request receipts or PDF statements in Wave 1**—manual redaction of PDFs is what triggers $5,000+ fee quotes.
2. **Wave 2 — Targeted Proof:** Run automated anomaly checks on the CSV, cross-check suspicious vendors against public corporate/property records, then FOIA receipts, statements, and emails *only* for the top unexplained leads.

* **Expected Wave 1 cost:** $0–$150 per agency (Charlottesville waives fees under 15 minutes of staff time).
* **Expected turnaround:** 2–4 weeks (5 working days initial response + optional 7-working-day extension).

---

## Where to File

### Primary Targets

| Agency | Portal | FOIA Contact |
|---|---|---|
| **City of Charlottesville** | [Submit a FOIA Request](https://www.charlottesville.gov/774/Submit-a-FOIA-Request) | City Attorney's Office · `FOIA@charlottesville.gov` · (434) 970-3827 |
| **Albemarle County** | [Albemarle FOIA Portal](https://www.albemarle.org/government/county-attorney/freedom-of-information-act) | James Douglas · `jdouglas@albemarle.org` · (434) 972-4067 ext. 7930 |

### School Divisions (Separate Public Bodies)

Virginia school divisions are legally separate from city/county governments and account for ~40–55% of local tax spending.

| Agency | FOIA Contact |
|---|---|
| **Charlottesville City Schools (CCS)** | Amanda Korman Simalchik · `kormana1@charlottesvilleschools.org` |
| **Albemarle County Public Schools (ACPS)** | Jason Grant · `FOIArequest@k12albemarle.org` |

---

## Virginia FOIA Rules to Know

* **Virginia Citizenship Required (`Va. Code § 2.2-3704(A)`):** The requester must be a Virginia citizen and include their name and Virginia street address.
* **CSV Export Right (`Va. Code § 2.2-3704(G)`):** Exporting an existing database to CSV/XLSX and excluding exempt columns (such as full card numbers) is legally *not* "creating a new record."
* **Timeline (`Va. Code § 2.2-3704(B)`):** Agencies must respond within **5 working days**, with one **7-working-day extension** allowed if practically impossible (12 working days max).
* **Cost & Clock Tolling (`Va. Code § 2.2-3704(F), (H)`):** Charges are limited to actual base staff time (no general overhead). Request an advance written estimate. Estimates and deposits (permitted if estimated cost exceeds $200) **pause the statutory clock** until you reply or pay—respond the same day.
* **Disputes:** If an agency stalls or inflates fees, contact the [Virginia FOIA Advisory Council](https://foiacouncil.dls.virginia.gov/) (`foiacouncil@dls.virginia.gov` · (804) 698-1810) for free mediation.

---

## Wave 1 FOIA Template

Copy, fill in the bracketed fields, and submit to each target agency.

```text
Subject: Virginia FOIA Request – Purchasing Card (P-Card) Policies and Transaction Data

Dear FOIA Officer,

Pursuant to the Virginia Freedom of Information Act (Va. Code § 2.2-3700 et seq.), I am a citizen of the Commonwealth of Virginia residing at [YOUR VIRGINIA STREET ADDRESS] requesting electronic copies of the following public records for [City of Charlottesville / Albemarle County]:

1. Current Purchasing Card (P-Card) policies, handbooks, and procurement manual sections governing single-transaction limits, monthly limits, split-transaction prohibitions, and restricted merchant categories (PDF).

2. A complete electronic database export (CSV or Excel .xlsx) of all Purchasing Card (P-Card) / government credit card transactions posted from January 1, 2025 through the date of this request, including all standard non-exempt fields maintained in the card management or ERP system:
   - Transaction date and posting date
   - Cardholder name (or unique cardholder identifier, if any name is legally exempt)
   - Department / division / cost center
   - Merchant / vendor name, city, and state
   - Merchant Category Code (MCC) and description
   - Transaction amount
   - General ledger / account code and description
   - Transaction description, memo, or business purpose

Please exclude full credit card account numbers or other statutorily exempt fields. Pursuant to Va. Code § 2.2-3704(G), excising exempt fields from a database and converting data into CSV or Excel does not constitute creating a new public record. I am not requesting paper/PDF receipts or monthly statements at this time.

Please provide an itemized written cost estimate pursuant to Va. Code § 2.2-3704(F) before incurring charges exceeding $50. Electronic delivery is preferred.

Sincerely,
[Your Full Name]
[Your Virginia Street Address]
[Your Email & Phone Number]
```

*(Optional Item 3: Request the Accounts Payable / Checkbook vendor payment ledger in CSV/XLSX for the same dates to audit non-card vendor payments.)*

---

## Analysis Checklist

Run deterministic scripts (Python/SQL) on the CSVs before reviewing clusters with an LLM:

1. **Single-Cardholder Exclusive Vendors:** Vendors receiving high cumulative spend (e.g., >$5k–$10k) where only **one** cardholder ever transacts with them.
2. **Split Transactions & Limit Avoidance:** Same cardholder + same vendor within 1–7 days summing over single-transaction or small-purchase caps; clustering right below policy limits (e.g., $2,400–$2,499, $2,900–$2,999, $4,900–$4,999).
3. **P2P & Payment Processors:** Charges containing `PAYPAL`, `VENMO`, `SQ *`, `CASH APP`, `STRIPE`, `ZELLE`, or individual personal names.
4. **Cardholder–Vendor Overlap:** Fuzzy-matching cardholder names against vendor names.
5. **High-Risk Spend Patterns:** Round-dollar recurring charges, weekend/holiday charges in non-emergency departments, gift cards, resalable electronics, rent/utilities, alcohol, food delivery apps, and cardholders spending 5×+ above department peers.

---

## Verification & Wave 2

Anomalies are leads, not proof. Before making any public claim:

1. **Corporate Filings:** Look up suspicious LLCs/vendors in the [Virginia SCC Clerk's Information System (CIS)](https://cis.scc.virginia.gov/)—check the registered agent, principal office address, and formation date.
2. **Property Records:** Cross-check vendor addresses against Charlottesville GIS / Albemarle GIS-Web real estate assessment records for ties to employees or relatives.
3. **Wave 2 FOIA:** Request itemized receipts, monthly statements, supervisor approvals, and relevant emails *only* for the specific flagged transaction IDs and date windows.
4. **Escalation:** Share verified documentation with local investigative journalists (*Charlottesville Tomorrow*, *C-VILLE Weekly*, *The Daily Progress*, *VPM*) and/or refer directly to the City/County Internal Auditor, Commonwealth's Attorney, or the [Virginia Auditor of Public Accounts](https://www.apa.virginia.gov/).
