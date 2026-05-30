# Changelog

## [0.1] — 2026-05-29

### Added

- Initial profile.
- 17-category financial-customer-data taxonomy.
- 10-doctrine consent_basis taxonomy.
- 10 protection-level definitions including FinTech-unique `cleartext-but-flagged` for OFAC / sanctions match results AND `tokenized-with-redacted-image-only` for KYC documents.
- 2 categories default `tokenized-and-not-as-model-input-by-default` (Section 1071 demographic data with firewall pathway + ECOA-protected-class self-ID data).
- Retention envelope includes FinTech-specific `section-1033-data-portability-window` field + explicit regulator-floor citations.
- 8 vendor-due-diligence required artifacts including FinTech-specific vendor-mrm-validation-attestation + vendor-occ-frb-fdic-supervisory-readiness-attestation.
- Canonical example: Meridian Decision Card for VendorF CreditMind v4.x. Closes the FinTech 6-pack reference loop.

### Not yet

- Deposit-account-side overlay (this profile is consumer-credit-centric; deposit + payment + AML have different consent / retention shape).
- Section 1071 small business-specific overlay.
- Robo-advisor-specific overlay.
