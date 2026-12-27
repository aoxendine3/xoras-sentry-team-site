# Xoras Sentry Team Site

Public web front for the **Xoras Sentry Team** — a local-first, fail-closed repository auditing and supply-chain verification workbench built by **Anthony Oxendine / XORAS Systems**.

## What It Presents
- **Live Repository Security Posture:** Local static analysis, secret scanning, dependency hygiene, and SHA-256 receipt verification without sending private source trees to external cloud services.
- **Multi-Agent Review Workflow:** Transparent audit trails separating worker execution from independent critic review and final verification gates.
- **Cross-Platform Coverage:** Designed for Apple Silicon (macOS M4) and Windows execution nodes using standard reproducible CLI workflows.

## Architecture & Companion Repositories
- **Core Scanner:** [`aoxendine3/xoras-sentry`](https://github.com/aoxendine3/xoras-sentry) — open security scanning engine and CI workflow templates.
- **Agent Framework:** [`aoxendine3/xoras-agent-framework`](https://github.com/aoxendine3/xoras-agent-framework) — structured orchestration, trace verification, and containment contracts.
- **Organization Portal:** [`aoxendine3/xoras`](https://github.com/aoxendine3/xoras) — overview of the XORAS Systems ecosystem.

## Local Preview
Open `index.html` directly in a browser or serve the directory over localhost:

```bash
python3 -m http.server 8080
```

Then navigate to `http://127.0.0.1:8080`.

## Policies & Governance
- Community health files, security reporting, code of conduct, and contribution guidelines are maintained under the repository and organization `.github` defaults.
- **Copyright (c) 2026 Anthony Oxendine / XORAS Systems.** See `LICENSE` for terms.
