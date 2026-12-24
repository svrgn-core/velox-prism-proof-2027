# Zero-Cloud Architecture & Honest Limits

- **One-liner:** Reproducible before-and-after diff and local redaction checks — your raw exports stay on your machine.

## Verification Checklist
- Confirm zero outbound payload requests in DevTools Network during local text/JSON evaluation.
- Execute `cpp\prism_engine.exe` locally rather than uploading raw dumps to third-party endpoints.
- Do not market unshipped CLI flags (`--redact`, `--hash`, `--diff`) or unverified multi-OS runners as production guarantees.

## Known Constraints & Solo-Maintainer Risk
- **OS baseline:** Current verified binary baseline targets Windows (`.exe`).
- **Bus factor:** Single maintainer; mitigate lock-in with documented JSON outputs and exportable reports.
- **Liability:** No uptime SLA, no custody of keys/funds, and no regulatory compliance claims.
