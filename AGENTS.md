# Repository Ground Rules

This repository hosts Virginia FOIA documentation, templates, and deterministic audit tooling for Charlottesville and Albemarle County public spending records.

## 1. Never Publish Unverified Accusations
* Keep all committed code, column names, outputs, and prose **strictly neutral and factual** (e.g., `single_cardholder_vendor`, `short_window_multi_charge`, `policy_threshold_cluster`, `review_lead`).
* **Never** label unverified anomalies or named individuals/vendors as `"fraud"`, `"fraud_score"`, `"theft"`, `"kickback"`, `"embezzlement"`, or `"corrupt"` in committed files, generated reports, or UI.
* Anomalies are leads, not proof. Any public allegation against a named person or business requires Wave 2 receipts/corroboration, a documented opportunity to respond, and appropriate legal/editorial review.

## 2. Protect Raw Exports & Private Leads
* **Never commit raw agency exports** to git without explicit owner approval and a completed PII hygiene scan (Luhn-valid card numbers, SSNs, bank/routing numbers, medical details, and student identifiers in school memos).
* Keep unmodified agency files in gitignored `data/raw/` and log provenance (agency, FOIA ID, date received, SHA-256 hash).
* Keep unverified investigative notes, Wave 2 follow-ups, and SCC/GIS lead dossiers in gitignored `work/` or `notes/`.
* If an agency inadvertently releases live card numbers or SSNs, redact them locally and flag it immediately so the owner can notify the FOIA officer.

## 3. Deterministic Analysis Over LLM Guessing
* Compute all sums, counts, deduplications, split-window checks, and reconciliations **deterministically in code** (Python/SQL). Never rely on an LLM reading raw spreadsheet rows for quantitative claims.
* Always validate before scoring:
  * Preserve and separate credits, refunds, reversals, voids, and fees.
  * Group by `transaction_id` so multi-line GL allocations are not counted as separate purchases.
  * Exclude card-issuer payments from AP ledgers and intergovernmental transfers when aggregating across entities.
* Never hardcode assumed Charlottesville or Albemarle P-card dollar caps as established fact; load thresholds from the **historical policy** effective on each purchase date.

## 4. Citation & Accuracy Standards (`docs/`)
* Every statute, FOIA contact, fee rule, portal URL, or local policy figure in `docs/` must cite an official primary source and verification date.
* Distinguish verified direct retrieval from indexed official pages or unresolved discrepancies (e.g., conflicting published email addresses or procurement manuals).
* Do not confuse **Albemarle County, Virginia** with **Albemarle, North Carolina**.
* Do not overstate VFOIA rights or referral remits (e.g., FOIA Council is advisory, not mediation; Virginia APA's fraud hotline excludes ordinary local-government employees).
