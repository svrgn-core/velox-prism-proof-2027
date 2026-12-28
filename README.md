# Prism Verify — Deterministic Local Proof

Zero-cloud audit, diff, and integrity verification built around baseline `v3.1-baseline` (`d18cc6e`). Raw exports stay on your machine; buyers and auditors receive verifiable synthetic proof bundles and explicit scope boundaries.

## Core Modules

| Module | Function | Status |
| :--- | :--- | :--- |
| **Line-Ending / CRLF Diff** | Detects silent `\r\n` vs `\n` shifts before sign-off | `Active` |
| **Schema & Config Drift** | Flags structural and field changes across exports | `Active` |
| **Local Redaction Check** | Guards against unredacted PII or raw log leakage | `Planned` |
| **SHA-256 Proof Bundle** | Generates deterministic hashes to verify output integrity | `Active` |

## Execution Modes & Trust Boundaries

| Mode | Environment | Data Flow |
| :--- | :--- | :--- |
| **Local-Only (CLI / Offline)** | Air-gapped or local workstation | Zero cloud upload; raw files never leave the host |
| **CI/CD & Pre-Commit Hook** | Git / build pipelines | Runs checks prior to merge or release tagging |
| **Cross-Platform Parity** | Windows, WSL, Linux, macOS | Normalizes line-ending and encoding assumptions |
| **Async Proof Report** | Markdown/JSON + hash bundle | Delivered asynchronously without live calls or prod access |

## Proof Sample

- Synthetic sample & scope notes: [PROOF_REPORT_SAMPLE.md](./PROOF_REPORT_SAMPLE.md)
- Zero-cloud architecture & honest limits: [SECURITY_AND_ZERO_CLOUD.md](./SECURITY_AND_ZERO_CLOUD.md)
- Baseline reference: `v3.1-baseline` (commit `d18cc6e`)

## Honest Limits

- Not a SOC 2, ISO 27001, or legal compliance certification.
- Does not replace full smart-contract formal verification or penetration testing.
- Support is strictly asynchronous; no live 24/7 SLA or production credential handling.
