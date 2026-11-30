---
name: cso-security
description: >-
  Targeted STRIDE and OWASP Top 10 security review workflow. Automatically triggered
  when changes touch authentication, authorization, APIs, databases, user input,
  file handling, external services, or project dependencies.
---

# CSO Security Audit

Run this targeted security review when designing or verifying changes that cross trust boundaries (auth, APIs, DB queries, user input, uploads, webhooks, external APIs, or dependencies). Never modify files unless authorized with `implement`.

## Threat & Vulnerability Checklist

1. **Access Control & Auth (Spoofing / Elevation of Privilege):**
   - Verify authentication is enforced on every non-public endpoint/action.
   - Check object-level and role/tenant authorization (prevent IDOR and privilege escalation).
2. **Untrusted Input & Injection (Tampering):**
   - Check SQL/NoSQL parameterization, command execution escaping, template/HTML escaping (XSS), SSRF protections on user-supplied URLs, and path-traversal guards on file operations.
3. **Secrets, PII & Logging (Information Disclosure):**
   - Scan diffs and new logs for hardcoded keys, tokens, credentials, or sensitive PII.
   - Ensure error responses do not leak stack traces, internal paths, or secrets to clients.
4. **Abuse & Availability (Denial of Service):**
   - Check payload size limits, pagination bounds, timeouts on external calls, and rate-limiting on sensitive endpoints.
5. **Dependencies & Supply Chain:**
   - Run the project's available vulnerability/audit command (e.g., `npm audit`, `pip-audit`) and secret scan when dependencies or configs change.

## Output & Cleanup

- Report findings specifically (file path, line/symbol, risk, *why* it matters, and a concrete fix).
- Ensure any temporary accounts, tokens, or test payloads used during security verification are deleted immediately afterward.
- Explicitly note if automated security tooling is missing from the repository.
