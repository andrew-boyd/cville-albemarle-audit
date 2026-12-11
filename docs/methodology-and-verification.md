# Audit Methodology, Verification Limits & Escalation

Verified against official sources on **December 10, 2026**.

---

## 1. Pre-Scoring Data Validation

Before running any anomaly heuristics, validate the raw exports and log every transformation while keeping original agency files read-only:

1. **Coverage & Period Integrity:** Verify earliest/latest posting and transaction dates, included entities/funds/card programs (standard P-cards, travel, fleet, virtual, inactive cards), and any ERP/bank system migrations during the window.
2. **Signs, Credits & Reversals:** Confirm whether refunds, chargebacks, disputes, voids, and fees appear as negative amounts or separate transaction-type codes so gross vs. net totals are accurate.
3. **Allocation Structure:** Distinguish total card-transaction amount from split General Ledger (GL) allocation rows—one purchase split across three cost centers can look like three transactions if not grouped by `transaction_id`.
4. **Reconciliation & Double-Counting:** Reconcile sum totals against any agency control totals. When combining AP checkbooks with P-card ledgers, exclude AP payments made directly to the card-issuing bank (otherwise every P-card purchase is counted twice). Likewise, exclude intergovernmental transfers when aggregating locality + school/authority ledgers.

---

## 2. Anomaly Heuristics & False-Positive Controls

Every heuristic below surfaces **leads**, not proof of waste or fraud. Calibrate thresholds against the **actual historical policy** obtained in Wave 1 rather than arbitrary numbers.

| Heuristic | What It Flags | Common Benign Explanations & Controls |
|---|---|---|
| **Single-Cardholder Exclusive Vendors** | High cumulative spend with a vendor used by only one cardholder. | A designated departmental buyer (e.g., IT or facilities) often manages specialized vendors. Measure exclusivity within covered programs and cross-check against AP vendor spend before flagging. |
| **Split Transactions / Limit Avoidance** | Multiple charges by the same cardholder (or across cardholders) to the same vendor in a short window summing over the policy cap, or clustering just below caps. | Test against the **policy and individual card limit effective on the purchase date**. Check shared invoices, POs, projects, and approvals; also check splits across P-card + AP/reimbursement. |
| **Payment Processors & Personal Names** | Merchant descriptors containing `PAYPAL`, `VENMO`, `SQ *`, `CASH APP`, `STRIPE`, `ZELLE`, or individual names. | Small local businesses legitimately use Square/Stripe/PayPal. Treat these as merchant-identification leads requiring itemized receipts, not proof of personal transfers. |
| **Cardholder–Vendor Name Overlap** | Fuzzy matches between cardholder names and vendor names. | Common surnames, sole proprietors, and coincidental strings produce false matches. Require independent identity confirmation. |
| **High-Risk Spend Patterns** | Round-dollar recurring hits, weekend/holiday charges, gift cards, electronics, rent/utilities, alcohol, delivery apps, or high-spend peer outliers. | Use **transaction date** (not posting date) for weekend/holiday tests. Compare against business purpose, emergency/24-7 duty schedules, contracts, and documented policy exceptions. MCC codes alone do not prove what item was purchased. |

### Additional Forensic Tests to Include

* **Duplicate payments** across P-card, AP/checkbook, and employee reimbursement records (same vendor + amount + nearby date).
* **Unmatched credits/returns** or frequent disputed transactions.
* **Self-approval** (cardholder ID equals approver ID).
* **Delayed reconciliation** or repeated missing-receipt certifications.
* **Post-termination card activity** (if matched against employee roster/separation dates).
* **Baseline random sample:** Include a small random sample of ordinary transactions in Wave 2 to test control compliance outside your chosen anomaly patterns.

---

## 3. Corporate & Property Verification (and Evidentiary Limits)

### Corporate Filings

* **Primary Source:** [Virginia SCC Clerk's Information System (CIS)](https://cis.scc.virginia.gov/) ([Official CIS FAQ](https://www.scc.virginia.gov/businesses/business-faqs/cis-faq/)).
* **What to Check:** Entity status, formation date (e.g., formed shortly before municipal billing began), principal office address, registered agent, and officers/directors where filed.
* **Evidentiary Limit:** A registered agent may be an attorney or commercial service company; SCC records alone do **not** establish beneficial ownership or employee self-dealing ([SCC Registered Agents FAQ](https://www.scc.virginia.gov/businesses/business-faqs/registered-agents/)).

### Local Property & GIS Lookups

* **City of Charlottesville:** Use the 2026 [Charlottesville GIS Viewer](https://www.charlottesville.gov/gisviewer) ([City launch notice](https://www.charlottesville.gov/m/newsflash/Home/Detail/2689)).
* **Albemarle County:** Use the current [Albemarle County GIS Mapping page](https://www.albemarle.org/government/information-technology/geographic-information-system-gis-mapping) rather than legacy "GIS-Web" bookmarks.
* **Evidentiary Limit:** Property ownership does not alone establish residence, employment, kinship, or control of a tenant business. Verify ownership during the **historical transaction period**, not just today.

### Pre-Publication Standard

For serious leads, add Wave 2 requests for vendor onboarding records, contracts, conflict-of-interest disclosures, and recusals, and give both the agency and affected individual a documented opportunity to respond before any public claim.

---

## 4. Verified Escalation & Referral Channels

Distinguish clearly between **accounting errors**, **policy noncompliance**, and **suspected criminal conduct**.

### Official Local & State Reporting

* **Albemarle County & ACPS:** [Albemarle Fraud, Waste & Abuse Reporting System](https://www.albemarle.org/government/finance-and-budget/fraud-waste-abuse-1928) — expressly covers county and school P-card misuse.
* **Suspected Crimes:** Refer documented evidence directly to the appropriate local law-enforcement agency or Commonwealth's Attorney.
* **Virginia Auditor of Public Accounts (APA) — Narrow Jurisdiction:** Do **not** use the APA fraud hotline for ordinary City of Charlottesville or Albemarle County employees. The [APA Fraud Reporting page](https://www.apa.virginia.gov/resources/fraud-reporting) explicitly excludes ordinary local-government officials and employees; its remit covers state agencies/employees (such as UVA, subject to jurisdictional review) and certain local constitutional officers *only* regarding state funds collected.
* **Internal Audit Caveat:** Neither Charlottesville nor Albemarle publishes a general public-facing "City/County Internal Auditor" intake office matching that generic title. ACPS's [30-60-90-Day Plan](https://www.k12albemarle.org/our-division/superintendents-office/30-60-90-day-plan) references implementing a contracted internal-audit function—verify operational status before treating it as an active public reporting channel.

### Local Investigative Journalism

Established local outlets with legal review and reporting capacity:

* *Charlottesville Tomorrow*
* *C-VILLE Weekly* — accepts newsroom tips ([C-VILLE FAQ](https://c-ville.com/faq/))
* *The Daily Progress*
* *VPM News* — publishes news-tip channels ([VPM Member Guidebook PDF](https://assets.vpm.org/06/7c/01b512604d1fa4b28df34558b611/vpm-member-guidebook-v10-25.pdf))
* Directory reference: [UVA Library Charlottesville/Virginia Local Media Guide](https://guides.lib.virginia.edu/c.php?g=514751&p=10965816)
