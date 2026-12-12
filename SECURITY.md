# Security

## Report a vulnerability

Report privately with GitHub Security Advisories. On this repository, open **Report a vulnerability**:

<https://github.com/Jithin-J-Nair/Xray-Excel/security/advisories/new>

Do not open a public issue, pull request, or discussion for a suspected vulnerability. Do not email a report. This project has no security email address.

Include what you can without secrets or personal data:

- the area (upload, parse, export, auth, storage, jobs, or the worker)
- what an attacker could do
- whether you have a proof of concept (describe it; do not attach real workbooks, credentials, or tokens)

The maintainer replies on the advisory.

## Scope

Fixes land on the default branch, `main`. This repository has no versioned releases. Older clones are unsupported.

Please report issues that let someone read or change another person's workbooks, bypass the production access gate, escape the storage root, or turn a crafted file into unexpected code execution. Product limits that the README already states (no Excel parity, no financial sign-off, Basic Auth is a shared gate) are not vulnerabilities by themselves.
