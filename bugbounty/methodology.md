# Methodology (web apps)

A checklist for authorized, in-scope testing. Work top to bottom per target.

## 0. Scope lock
- [ ] Policy read; in/out-of-scope assets recorded in `programs/<handle>/scope.md`
- [ ] Rules noted: rate limits, forbidden actions (DoS, spam, SE), test-account requirement
- [ ] Known/duplicate issues section checked

## 1. Recon (passive first)
- [ ] Enumerate subdomains of in-scope wildcards
- [ ] Map live hosts, tech stack, frameworks, versions
- [ ] Find endpoints: JS files, sitemaps, API docs, historical URLs
- [ ] Note auth model (session, JWT, OAuth), roles, multi-tenancy

## 2. Access control (highest ROI, lowest noise)
- [ ] IDOR: swap IDs/UUIDs across your own two test accounts
- [ ] Vertical privesc: user → admin endpoints
- [ ] Horizontal: access another tenant's object
- [ ] Forced browsing to admin/internal paths

## 3. Authentication & session
- [ ] Password reset / token flaws, account takeover chains
- [ ] JWT: alg confusion, weak secret, missing signature check
- [ ] OAuth: redirect_uri validation, state/CSRF, token leakage
- [ ] Session fixation, logout/invalidation

## 4. Injection & server-side
- [ ] SQLi / NoSQLi in params, headers, JSON
- [ ] SSRF via URL/webhook/import features
- [ ] SSTI, command injection in rendering/processing features
- [ ] XXE on XML upload/parse endpoints

## 5. Client-side
- [ ] Reflected / stored / DOM XSS
- [ ] CSRF on state-changing requests
- [ ] CORS misconfig, postMessage, open redirect

## 6. Business logic
- [ ] Price/quantity tampering, coupon/credit abuse
- [ ] Race conditions on limited actions
- [ ] Workflow bypass (skip steps, replay)

## 7. Info disclosure
- [ ] Secrets in JS / responses / error pages
- [ ] Exposed `.git`, backups, config, debug endpoints
- [ ] Verbose stack traces

## Reporting
- One clear vuln per report. Minimal reproducible PoC. Realistic impact.
- Severity via CVSS. Suggest remediation. Use `templates/report.md`.
