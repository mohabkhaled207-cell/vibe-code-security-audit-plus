# Vibe-Code Security Audit Plus

A practical, evidence-based security-audit skill for AI-built applications.

**Language:** Arabic-first documentation with English technical identifiers.  
**Scope:** Use only on applications you own or are explicitly authorized to assess.

## What it covers

The framework reviews 30 areas, including authentication and authorization, IDOR, secrets, payment and business-logic abuse, AI prompt injection and tool abuse, XSS, file uploads, database rules, CSRF, SSRF, CORS, security headers, sessions, rate limiting, dependency supply-chain risks, CI/CD, cloud storage, webhook replay, logging, encryption, and backup recovery.

## Repository layout

- `SKILL.md` — instructions for an AI coding assistant to conduct the audit safely.
- `references/audit-checklist.md` — the 30-area checklist, severity definitions, report structure, and reusable audit prompt.

## Safety model

The default mode is read-only/report-only. No code, data, permissions, secrets, infrastructure, or production settings should be changed during the audit. Remediation requires explicit approval, is performed one finding at a time, and includes a minimal diff and regression test.

## How to use

Use `SKILL.md` in an AI coding environment that supports reusable skills. Keep the `references/` directory alongside it so the linked checklist remains available.

## License

Original skill and checklist content are released under the MIT License. See [LICENSE](LICENSE).
