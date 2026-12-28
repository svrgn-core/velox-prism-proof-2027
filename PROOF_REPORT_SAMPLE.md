# Prism Verify — Synthetic Audit Proof Sample

- Baseline reference: `v3.1-baseline` (commit `d18cc6e`)
- Dataset status: Synthetic / dummy fixture only (no customer logs, no PII)
- Scope note: Deterministic local metric comparison and redaction proof — not a SOC2, ISO, or GDPR certification.

## Smoke Test Comparison (`Hello World`)

| Source | chars | words | lines | digits | uppercase | word_char_ratio | preview |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Browser UI (`app.js`) | 11 | 2 | 1 | 0 | 2 | 0.1818 | `Hello World` |
| Native CLI (`echo Hello World \| cpp\prism_engine.exe`) | 12 | 2 | 2 | 0 | 2 | 0.1667 | `Hello World\n` |

## Deterministic Digest Reference (Fixture Only)

- Compute locally before sharing any bundle: `sha256sum PROOF_REPORT_SAMPLE.md` (Linux/WSL) or `certutil -hashfile PROOF_REPORT_SAMPLE.md SHA256` (Windows CMD)
- Sample fixture digest format: `sha256:<64-hex-digest-generated-locally>` (replace with actual output of the command above; never hand-type or claim third-party attestation)

## Findings & Drift Notes

- Line-ending / trailing newline drift: `echo` appends a newline (`\n`), shifting `chars` (11 -> 12), `lines` (1 -> 2), and `word_char_ratio` (0.1818 -> 0.1667). Treat silent matches across differing line counts as a parser review item, not a compliance pass.
- Integrity boundary: SHA-256 verifies local byte consistency only; it does not replace code signing, formal verification, or independent attestation.

## Engagement Boundaries (Draft)

- Delivery: Fixed-scope synthetic or anonymized export review.
- Support: Asynchronous only (GitHub Issues or email); no live 24/7 SLA, phone/Zoom SLA, or production credential handling.
- Billing separation: Keep manual audit invoices separate from automated software licensing or MoR terms.
