# Data Publishing & Legal Risk Policy

*(Informational summary of Virginia legal standards and repo hygiene—not formal legal advice.)*

## 1. Publishing Raw Public Records

* **VFOIA imposes no restriction on republishing** records lawfully obtained under `Va. Code § 2.2-3700 et seq.`.
* **First Amendment protection:** Under *The Florida Star v. B.J.F.*, 491 U.S. 524 (1989), publishing truthful information about a matter of public significance lawfully obtained from government records is strongly protected against civil liability or state punishment.
* **Virginia privacy torts:** Virginia does not recognize common-law privacy claims for "public disclosure of private facts" or "false light." Statutory privacy liability under [`Va. Code § 8.01-40`](https://law.lis.virginia.gov/vacode/title8.01/chapter3/section8.01-40/) is limited to unauthorized use of a person's name or likeness for **advertising or trade (commercial) purposes**.

## 2. Where Actual Risk Lives

### Defamation & Defamation by Implication (Primary Risk)
Publishing unmodified government records as released is low risk. Legal exposure arises from **editorial commentary, labels, or implications** added to the data—for example, publishing a table titled *"Suspected Fraudsters"*, assigning a `"fraud_score"` to a named employee, or implying criminal conduct or self-dealing without proof.

* **Repo rule:** Keep all public data, scripts, column names, and reports strictly neutral and factual (e.g., `single_cardholder_vendor`, `short_window_multi_charge`, `review_lead`). Never label unverified anomalies as `"fraud"`, `"theft"`, `"kickback"`, or `"embezzlement"`.
* **Pre-publication standard:** Do not publish accusations against a named individual or business without Wave 2 receipts/corroboration, a documented opportunity to respond, and either Virginia media-counsel review or handoff to a local newsroom with legal review.

### Accidental Agency Leaks (PII & Live Account Numbers)
Agencies occasionally fail to strip sensitive identifiers (full credit-card numbers, SSNs, routing/bank account numbers, medical details, or student names in school memos) from exported CSVs or memo fields. Even where constitutional protections limit liability, publishing live payment credentials or student PII risks real harm and violates GitHub's Terms of Service.

* **Repo rule:** Run every received export through an automated PII/card-number hygiene scan **before** publishing or committing anything:
  * Check for Luhn-valid 13–19 digit payment card numbers, SSN patterns, and routing/account numbers.
  * Inspect free-text memo/description fields for student names (CCS/ACPS), medical details, or personal contact data.
  * If an agency inadvertently releases live card numbers or SSNs, redact them locally before publishing and notify the agency's FOIA officer.

### Third-Party Copyright (Wave 2 Attachments)
Raw financial transaction tables and facts are not copyrightable. However, Wave 2 responses may include third-party vendor proposals, manuals, or creative attachments that carry third-party copyright. Summarize or cite those materials rather than bulk-republishing copyrighted third-party documents.

## 3. Provenance & File Handling

* Keep unmodified agency files read-only in gitignored `data/raw/`.
* Record provenance metadata for every released dataset: agency name, FOIA request ID, date received, covered date range, SHA-256 hash of the original file, and a log of any PII redactions applied prior to publication.
* Keep unverified investigative notes, Wave 2 leads, and draft referrals in gitignored `work/` or `notes/` until verified and cleared for publication.
