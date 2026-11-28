# Vibe-Code Security Audit Plus — 30-Point Checklist

## Scope and safe operating rules

This checklist is for applications the reviewer owns or is explicitly authorized to assess. Default to **REPORT ONLY**. Map the architecture and data flows before judging security. Do not mutate production data, change settings, permissions, secrets, schemas, or infrastructure during the audit. Use local/staging environments and synthetic data. Ask before tests that may alter data, send messages, incur costs, or affect availability. Never print complete secrets. Do not commit, push, deploy, rotate keys, or rewrite Git history without separate explicit approval.

Use these statuses consistently:
- **CONFIRMED VULNERABLE** — direct code evidence or a safe, reproducible test.
- **LIKELY VULNERABLE** — strong indicators, but further verification is required.
- **SAFE (REVIEWED)** — the specific path was inspected and suitable controls were verified.
- **NOT APPLICABLE** — the feature does not exist.
- **NEEDS MANUAL CHECK** — evidence depends on external settings or behavior unavailable in source.
- **NOT REVIEWED** — not assessed.

Do not infer safety from missing evidence.

## Discovery before review

Identify the actual framework, language, runtime, package manager, frontend/backend boundaries, API routes, server actions, middleware, edge/serverless functions, webhooks, authentication, roles, tenants/stores, databases, storage, payment/email/SMS providers, AI integrations, dependencies, environment-variable names, CI/CD, deployment configuration, backups, and sensitive assets. Trace user-controlled data through validation, authorization, storage, external services, and responses. Do not assume a particular stack.

## 30 security areas

### 1. Admin pages and internal routes
Inspect admin/dashboard pages and every administrative API or server action. Enforce authorization on the server; hiding controls or redirecting in the UI is not sufficient.

### 2. IDOR and object-level authorization
For every read/update/delete using an ID from URL, body, or query, verify server-side ownership and role permissions. Check horizontal and vertical access and tenant/store isolation.

### 3. Secrets and API keys
Search source, bundles, responses, logs, and Git history for credentials and tokens. Distinguish intentionally public keys from service/admin secrets. Mask values in reports.

### 4. Price and total manipulation
Recompute prices, discounts, shipping, taxes, and totals on a trusted server-side source. Never trust browser-supplied totals or unit prices.

### 5. Quantity and inventory manipulation
Validate positive integer quantities and maximums. Check stock constraints, concurrency, negative/zero/oversized values, and atomic inventory updates.

### 6. Fake payments and payment webhooks
Verify webhook signatures, amount, currency, order ID, transaction state, replay protection, and idempotency. A client must not mark an order as paid. Manual transfers remain pending until verified.

### 7. Coupon and promotion abuse
Check expiry, per-user/per-coupon limits, minimum spend, stacking, race conditions, and atomic redemption constraints.

### 8. Privilege escalation and mass assignment
Use field allowlists for registration/profile updates. Prevent users from changing role, admin flags, balances, verification state, or other privileged fields.

### 9. Brute force, OTP, and account recovery
Check per-account and per-IP rate limits, OTP entropy/expiry/single use, session rotation, user-enumeration behavior, and reset-flow protections.

### 10. AI prompt injection and tool abuse
Treat model output and retrieved content as untrusted. Enforce user identity, data ownership, and operation limits on the server before refunds, discounts, order changes, or data disclosure.

### 11. Cross-site scripting (XSS)
Inspect user-controlled rendering, raw HTML, Markdown, `dangerouslySetInnerHTML`, `innerHTML`, and `v-html`. Verify contextual encoding and safe sanitization.

### 12. File uploads and storage
Validate MIME/content signatures, size, dimensions, filenames, paths, SVG/HTML handling, scanning, access controls, signed URLs, and separation of active content from the app origin.

### 13. Environment files and Git history
Inspect tracked files and available branches/commits for exposed secrets. Do not print values. Recommend revocation/rotation first; do not rewrite history or push without approval.

### 14. Databases, injection, and backups
Review SQL/NoSQL injection, unsafe query construction, RLS or Firebase rules, read/write/delete permissions, service-key use, backup protection, and recoverability.

### 15. Cross-site request forgery (CSRF)
Review state-changing cookie-authenticated operations, CSRF tokens, Origin checks, and SameSite settings. CORS alone is not CSRF protection; sensitive GET routes must not mutate state.

### 16. Server-side request forgery (SSRF)
Inspect backend fetches of user/AI/webhook-provided URLs. Block loopback, private, link-local, and cloud-metadata ranges. Restrict protocols/hosts and handle DNS rebinding, redirects, size, and timeouts.

### 17. CORS
Review allowed origins, credentials, methods, and headers. Never combine wildcard origins with credentials. CORS does not replace authentication or authorization.

### 18. Security headers
Review CSP, HSTS, X-Content-Type-Options, Referrer-Policy, frame-ancestors/X-Frame-Options, and Permissions-Policy. Avoid breaking changes; consider report-only rollout and testing.

### 19. Sessions and cookies
Check Secure, HttpOnly, SameSite, session ID rotation, expiry, logout/revocation, token storage, remember-me, reset flows, and session fixation.

### 20. Authorization matrix and tenant isolation
Build a role/resource/action matrix for read/create/update/delete/export. Verify horizontal and vertical access controls and tenant/store boundaries in both server code and database policies.

### 21. API abuse, rate limits, and resource exhaustion
Check per-user/IP/route limits; search/export/upload/OTP/message/AI quotas; pagination and payload limits; timeouts, concurrency, cost controls, and GraphQL complexity where applicable.

### 22. Dependencies and software supply chain
Review direct/transitive packages and lockfiles, known vulnerabilities, abandoned or suspicious packages, typosquatting, lifecycle scripts, and package sources. Do not update dependencies without approval.

### 23. CI/CD, GitHub, and deployment
Review Actions token permissions, secrets, branch protection, build logs/artifacts, preview deployments, deploy hooks, environment separation, debug files, source maps, and exposed backups.

### 24. Cloud storage and CDN
Review bucket visibility and list/read/write/delete permissions, signed URL expiry, CORS, cache headers, tenant separation, public leakage, retention, and deletion behavior.

### 25. Business logic and state transitions
Review order/payment/refund/shipping/subscription transitions. Prevent skipped or repeated transitions, post-closure edits, race conditions, inconsistent atomic operations, and ownership violations.

### 26. Webhook replay and idempotency
Verify signatures and timestamps, enforce replay windows, deduplicate event/transaction IDs atomically, and do not rely on source IP alone.

### 27. Logging, monitoring, and privacy
Log security-relevant events without passwords, OTPs, tokens, or sensitive payment data. Protect logs from tampering, restrict access/retention, and review alerting and incident response.

### 28. Encryption and data protection
Review TLS, encryption at rest where appropriate, key management/rotation, password hashing (e.g. Argon2id or bcrypt), data minimization, retention, deletion, export, and internal access. Do not invent compliance requirements.

### 29. Security misconfiguration
Check debug mode, stack traces, directory listing, default credentials, permissive policies, unnecessary services/endpoints, verbose errors, weak preview/staging settings, and exposed dumps/source maps.

### 30. Backup and disaster recovery
Review backup frequency, retention, encryption, access separation, deletion/ransomware protection, and restore procedures. Test restores only in an isolated environment with explicit approval. Record RPO/RTO only when known.

## Stack-specific checks (only when detected)

### Firebase / Firestore / Storage
Inspect all relevant rule paths, not samples. Verify `request.auth`, ownership, role claims, tenant isolation, field validation, and restrictions on sensitive fields. Review Storage rules, file size/type/path. Admin SDK bypasses Firebase Security Rules, so every server endpoint using it needs its own authorization. Firebase web config/API keys are not automatically secrets; evaluate rules and exposed data.

### Next.js / React / Vercel
Distinguish Server Components, Client Components, Route Handlers, Server Actions, and Middleware. Middleware alone is not sufficient authorization for every resource. Review `NEXT_PUBLIC_` values, preview deployments, environment scopes, build logs, headers, caching, server props, API responses, and ISR/CDN leakage.

### Supabase
Review RLS for every table/view/function, anon/authenticated policies, service-role exposure, storage policies, RPC functions, `SECURITY DEFINER`, and `search_path`.

### GitHub
Review secrets, Actions permissions, branch protection, Dependabot/secret scanning when enabled, and deployment workflows. A private repository does not make committed secrets safe.

## Severity and confidence

- **Critical:** broad control or severe, exploitable data/system compromise (e.g. full admin bypass, active service-key exposure, unauthorized payment/refund).
- **High:** account compromise, sensitive data exposure, cross-user access, or privilege escalation (e.g. sensitive IDOR, open RLS).
- **Medium:** limited impact or additional conditions (e.g. constrained XSS, missing rate limit on a lower-risk route).
- **Low:** defense-in-depth weakness with limited direct impact (e.g. a missing header without a demonstrated exploit path).
- **Informational:** observation or improvement that does not establish a vulnerability.

Also record confidence as High/Medium/Low and explain exploit preconditions, impact, and scope.

## Required report format

1. **Executive summary:** project, detected stack, date/scope, inspected and uninspected areas, findings by severity/confidence, top risks.
2. **Architecture map:** entry points, data flows, assets, roles, trust boundaries, external services.
3. **Coverage matrix:** all 30 areas with an explicit status, including NOT REVIEWED and NEEDS MANUAL CHECK.
4. **Findings:** ID (e.g. SEC-001), title, status, severity, confidence, exact file/line/route/rule/setting, evidence, safe exploit scenario, impact, remediation, regression test, and required owner decision.
5. **Remediation plan:** prioritize Critical, High, Medium, then Low; separate code fixes from external configuration/key/service changes.
6. **Residual risks and manual checks:** clearly identify what could not be verified.

## Reusable audit prompt

Act as a senior application security engineer. Audit only applications and infrastructure that I own or am explicitly authorized to assess.

**Discovery:** Map architecture, stack, entry points, trust boundaries, sensitive assets, data flows, roles, database/storage, payment providers, AI tools, CI/CD, and deployment. Detect the actual stack; do not assume one.

**Read-only audit:** Review all 30 areas above. Inspect source, route handlers, server actions, middleware, database rules/migrations, storage policies, dependencies/lockfiles, environment-variable usage, Git history when available, CI/CD, and deployment configuration. Do not modify files, settings, data, permissions, secrets, or production resources. Do not run destructive or active tests against production. Use local/staging and ask before tests that may mutate data or incur cost.

For every finding provide ID, title, status, severity, confidence, exact file/line or external setting, evidence, safe exploit scenario, impact, recommended fix, regression test, and whether manual verification/owner approval is required. Use only the statuses defined above. Never claim SAFE without review or print full secrets. Distinguish code evidence from assumptions and external configuration.

**Report:** Write in Egyptian Arabic, retaining code, filenames, identifiers, and technical terms in English. Include an executive summary, architecture map, coverage matrix, severity-sorted findings, residual risks, and prioritized remediation plan.

**Remediation only after explicit approval:** Fix one finding at a time, starting with the highest-risk confirmed issue. Explain scope/risk before each change, show the minimal diff, add/update a regression test, run safe tests, report results, and wait for approval before proceeding. Do not add dependencies, change schemas, rotate keys, commit, push, or deploy without separate approval.
