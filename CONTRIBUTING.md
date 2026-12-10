# Contributing to Sovana Lab

Thank you for your interest in contributing to **Sovana Lab** (`sovana-lab`).

## Core Engineering Standards

1. **Deterministic & Lockstep Accuracy:**
   - Astronomical calculations, historical Vietnam timezone rules (`1945–1975`), and GIS mappings (`63 ↔ 34` provinces) must remain deterministic across **TypeScript**, **Python**, and **Rust** implementations.
   - Any change to kernel logic or lookup tables must pass the repository test suite and lockstep verification (`pnpm test`, `pnpm verify:lockstep`, `pytest` where applicable).
2. **Clean-Room & Licensing Compliance (`AGPL-3.0-only`):**
   - Do **not** submit code, rule tables, or classical texts copied from `NC-SA` (NonCommercial-ShareAlike) or proprietary sources.
   - All contributions are licensed under **AGPL-3.0-only** unless explicitly agreed otherwise in writing with Sovana Lab.
3. **Cross-School Integrity:**
   - Keep `nam-phai`, `toan-thu`, and `bac-phai-phi-tinh` rule silos strictly isolated. Do not mix school rules silently; document doctrinal differences in `empiricalForks`.
4. **Trademark & Brand Respect:**
   - Do not modify or repurpose protected marks in `brand/` without permission (see `TRADEMARK.md`).

## How to Submit a Pull Request

1. Fork the target repository (`sovana-lab/sovana` or `sovana-lab/vanmenh`) and create a feature branch from `main`.
2. Keep changes focused and minimal. Include tests for bug fixes or new calculation rules.
3. Run typecheck, build, and tests locally before opening a PR.
4. Fill out the Pull Request template clearly, noting any cross-language or schema impacts.
