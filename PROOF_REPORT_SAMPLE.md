# Velox Prism — Synthetic Audit Proof Sample

- Baseline reference: `Umbrella-Corporation` @ `d18cc6e` (tag `v3.1-baseline`)
- Dataset status: Synthetic / dummy fixture only (no customer logs, no PII)
- Scope note: Deterministic local metric comparison and redaction proof — not a SOC2, ISO, or GDPR certification.

## Smoke Test Comparison (`Hello World`)

| Source | chars | words | lines | digits | uppercase | word_char_ratio | preview |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Browser UI (`app.js`) | 11 | 2 | 1 | 0 | 2 | 0.1818 | `Hello World` |
| Native CLI (`echo Hello World \| cpp\prism_engine.exe`) | 12 | 2 | 2 | 0 | 2 | 0.1667 | `Hello World\n` |

## Findings & Drift Notes
- **Line-ending / trailing newline drift:** `echo` appends a newline (`\n`), shifting `chars` (11 -> 12), `lines` (1 -> 2), and `word_char_ratio` (0.1818 -> 0.1667). Treat silent matches across differing line counts as a parser review item, not a compliance pass.
- **Integrity boundary:** SHA-256 verifies local byte consistency; it does not replace third-party code signing or independent attestation.

## Engagement Boundaries (Draft)
- Delivery: Fixed-scope synthetic/anonymized export review.
- Support: Asynchronous only (email / GitHub Issues, target response within 48 business hours; no phone/Zoom SLA).
- Billing separation: Keep manual audit invoices separate from automated software licensing/MoR terms.
