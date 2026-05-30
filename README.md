# financial-customer-data-vault-contract-profile

> **Financial Customer Data Vault Contract Profile v0.1 draft.** Profile of the [AI Procurement Decision Card v0.3 vault-contract surface](https://github.com/mizcausevic-dev/decision-card-spec) scoped to **financial-customer + applicant + small-business-borrower data categories**. Names what tokenized / redacted / pseudonymized / cleartext access an AI financial-services tool may have to which financial-data category, under which `consent_basis`, with what retention envelope, and aligned to **GLBA + FCRA + ECOA + CFPB Section 1033 + BSA/AML + state-banking-regulator** expectations.

Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com). Closes the FinTech 6-pack.

> Status: v0.1 draft. Profile at [`profile.json`](./profile.json), canonical example at [`examples/meridian-vendorf-creditmind-decision-card.json`](./examples/meridian-vendorf-creditmind-decision-card.json).

## Data category taxonomy (17 categories)

The FinTech-unique categories vs prior verticals:

- **`section-1071-demographic-data`** — CFPB Section 1071 firewall: this data MUST be separated from the underlying credit-decision pipeline. Default: NOT a model input. Used only for downstream LAR submission + bias coverage measurement.
- **`alternative-data-cashflow`** + **`alternative-data-bnpl-history`** + **`alternative-data-utility-rent`** — explicit handling for alternative-data feeds (Plaid, MX, Yodlee, Klarna, Afterpay, Affirm, UltraFICO, ExperianBoost, eRent) under Section 1033 authorized-third-party-access basis.
- **`aml-screening-list-result`** — `cleartext-but-flagged` protection level for OFAC / PEP / sanctions match results (must reach the AI tool cleartext but be flagged for special handling).
- **`telephony-metadata`** — phone-based fraud-detection signals (T-Connect, Vesta) tokenized but available for fraud-engine ingestion.

## Consent basis taxonomy (10 doctrines)

`consumer-credit-application-signed` · `deposit-account-application-signed` · `payment-authorization-explicit` · `glba-financial-privacy-notice-compliant` · `fcra-permissible-purpose-credit-transaction-initiated` · `fcra-permissible-purpose-review-of-account` · `section-1071-required-collection` · `section-1033-authorized-third-party-access` · `bsa-aml-required-collection` · `judicial-order-or-subpoena`

## Retention envelope

All retention envelopes include FinTech-specific fields:

- `litigation-hold-trumps-deletion-trigger` (boolean)
- `section-1033-data-portability-window` (e.g. P30D consumer data portability window per Section 1033 final rule)
- Specific regulator-floor citations: ECOA 12 CFR §1002.12 (25-month), FCRA Reg V (12 CFR Part 1022), Section 1071 (12 CFR §1002.107 3-year minimum), BSA/AML (5-year minimum)

## Vendor due diligence required artifacts (8)

`vendor-soc2-type2` · `vendor-contract-with-audit-rights` · `vendor-mrm-validation-attestation` (OCC 2011-12 + FRB SR 11-7) · `vendor-glba-safeguards-attestation` · `vendor-data-residency-attestation` · `vendor-subprocessor-list-with-notice-window` · `vendor-section-1033-readiness-attestation` · `vendor-occ-frb-fdic-supervisory-readiness-attestation` (vendor commits to support federal-supervisor examination requests within agreed SLA)

## Canonical example

[`examples/meridian-vendorf-creditmind-decision-card.json`](./examples/meridian-vendorf-creditmind-decision-card.json) — Meridian Financial's Decision Card for VendorF CreditMind v4.x:

- **7 data categories mapped** with explicit protection levels + consent bases + retention envelopes per category.
- **Section 1071 demographic data** explicitly `tokenized-and-not-as-model-input-by-default` with firewall pathway documented.
- **Protected-class self-ID data** explicitly `tokenized-and-not-as-model-input-by-default` per ECOA 12 CFR §1002.5(b).
- **Alternative-data cashflow** explicitly under Section 1033 authorized-third-party-access basis with 30-day portability window.
- **8 vendor due-diligence artifacts** referenced including the FinTech-specific MRM validation + supervisory readiness attestations.
- **4 ongoing conditions** including the annual Section 1071 firewall attestation + 60-day subprocessor change notification (extended from 30-day standard per OCC supervisory expectations).

This Decision Card is referenced by the [`financial-decision-record-audit-stream`](https://github.com/mizcausevic-dev/financial-decision-record-audit-stream) canonical example via `decision_card_ref`, reviewed by the [`financial-applicant-bias-coverage-lab`](https://github.com/mizcausevic-dev/financial-applicant-bias-coverage-lab) bundle under the "quarterly-bias-coverage-bundle" condition, and referenced by the [`financial-ai-incident-card-profile`](https://github.com/mizcausevic-dev/financial-ai-incident-card-profile) incident via `affected_decision_card_ref`. **The FinTech 6-pack now closes the loop** — every artifact references every other artifact via shared identifiers (Decision Card ID `MERIDIAN-DEC-2026-FINTECH-0033`).

## Composes with

| Repo | Role |
| --- | --- |
| [`decision-card-spec`](https://github.com/mizcausevic-dev/decision-card-spec) | Base spec |
| [`financial-decision-record-audit-stream`](https://github.com/mizcausevic-dev/financial-decision-record-audit-stream) | Audit events bound to this Decision Card |
| [`financial-applicant-bias-coverage-lab`](https://github.com/mizcausevic-dev/financial-applicant-bias-coverage-lab) | Bias-coverage bundle the quarterly-review condition references |
| [`financial-ai-incident-card-profile`](https://github.com/mizcausevic-dev/financial-ai-incident-card-profile) | Incident Cards that reference this Decision Card |
| [`cfpb-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/cfpb-readiness-evidence-bundle) | Broader CFPB readiness bundle this Decision Card is filed under |
| [`state-financial-ai-disclosure-tracker`](https://github.com/mizcausevic-dev/state-financial-ai-disclosure-tracker) | Identifies which state's obligation set applies on the issued_at date |
| [`phi-vault-contract-profile`](https://github.com/mizcausevic-dev/phi-vault-contract-profile) | Sibling HealthTech vault contract |
| [`pii-student-vault-contract-profile`](https://github.com/mizcausevic-dev/pii-student-vault-contract-profile) | Sibling EdTech vault contract |
| [`mls-data-access-vault-contract-profile`](https://github.com/mizcausevic-dev/mls-data-access-vault-contract-profile) | Sibling PropTech vault contract |
| [`policyholder-data-vault-contract-profile`](https://github.com/mizcausevic-dev/policyholder-data-vault-contract-profile) | Sibling InsurTech vault contract |
| [`candidate-data-vault-contract-profile`](https://github.com/mizcausevic-dev/candidate-data-vault-contract-profile) | Sibling HR Tech vault contract |

## Compliance posture

FinTech-readiness scaffolding for AI Procurement Decision Card vault-contract evidence specific to financial-customer + applicant + small-business-borrower data. Supports an institution's program toward GLBA Safeguards (16 CFR Part 314) readiness, ECOA Reg B (12 CFR Part 1002) recordkeeping readiness, FCRA Reg V (12 CFR Part 1022) permissible-purpose readiness, CFPB Section 1071 firewall readiness, CFPB Section 1033 data-portability readiness, BSA/AML readiness, OCC/FRB/FDIC supervisory examination readiness, and state-banking-regulator examination readiness. Does not by itself establish compliance with any statute. Per the standing public-language guardrail: *readiness · evidence · posture · controls · scaffolding* — never "GLBA-compliant" or "CFPB-attested" without an external attestation.

## License

MIT — see [`LICENSE`](./LICENSE).
