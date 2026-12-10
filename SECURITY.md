# Security Policy

## Supported Versions

Security fixes are applied to the `main` branch of active repositories in **Sovana Lab** (`sovana-lab/sovana` and `sovana-lab/vanmenh`) and published to the latest `sovana-mcp` npm release.

## Privacy & Zero-PII Architecture

- **VẬN MỆNH** (`vanmenh-tuvi.vercel.app`) is an Offline-First PWA with **zero database** and **zero server-side retention** of birth charts or personal data.
- **Remote MCP** (`/api/mcp`) is stateless and Zero-PII.
- **Local `sovana-mcp --sync-context`** is strictly opt-in, runs in `--dry-run` preview mode by default, and requires explicit `--apply` + `SOVANA_DOSSIER_DIR` to write locally.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately via **GitHub Security Advisories**:
- [`sovana-lab/sovana` Security Advisories](https://github.com/sovana-lab/sovana/security/advisories/new)
- [`sovana-lab/vanmenh` Security Advisories](https://github.com/sovana-lab/vanmenh/security/advisories/new)

Please include:
1. Repository, package version, or endpoint affected.
2. Steps to reproduce or proof-of-concept.
3. Potential impact and suggested remediation (if known).

We aim to acknowledge reports within **72 hours** and provide a remediation timeline after triage.
