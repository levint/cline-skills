# Severity Guide

Use this rubric to assign a severity level to each finding in the security review. Apply the highest level that fits — do not average down.

---

## Severity Levels

### Critical
- Exploitable with no authentication or trivially bypassed authentication
- Direct path to remote code execution (RCE), full data exfiltration, complete auth bypass, or privilege escalation to admin
- Examples: SQL injection on a public endpoint, unsafe deserialization of user-supplied data, hardcoded admin credentials, OS command injection

### High
- Exploitable by a low-privilege authenticated user, or by an unauthenticated attacker under common conditions
- Results in significant data exposure, partial auth bypass, or privilege escalation
- Examples: IDOR with no ownership check, JWT accepted with `none` algorithm, CSRF disabled on a stateful app, actuator `heapdump`/`env` exposed without auth

### Medium
- Requires specific preconditions, chaining with another vulnerability, or non-default attacker capabilities
- Limited blast radius when exploited alone
- Examples: Weak hash algorithm for non-password data, missing `@Valid` on an internal-only endpoint, verbose error messages, missing rate limiting on a low-value endpoint

### Low
- Defense-in-depth gap; not directly exploitable on its own
- Reduces the attacker's effort if combined with another vulnerability
- Examples: Missing `HttpOnly` cookie flag, log injection risk (logs not externally accessible), `SNAPSHOT` dependency in test scope, overly broad CORS on a public read-only API

### Info
- Hygiene observation with no direct exploit path in the current context
- Worth tracking for future hardening or compliance
- Examples: Debug logging enabled in non-production profile, unused security config left in codebase, dependency version unpinned but currently at a safe version

---

## Scoring Tips

- **Scope matters:** A `Critical` pattern in a public-facing microservice may be `High` in an internal-only service behind a VPN — note the context.
- **Chaining:** If two `Low` findings combine into a meaningful exploit path, raise both to `Medium` and note the chain.
- **Compensating controls:** If a pattern is flagged but a compensating control exists (e.g., CSRF disabled but the app is stateless with JWT + short-lived tokens), lower by one level and document the control.
- **When in doubt, go higher:** It is better to over-flag and have a developer confirm it's mitigated than to miss a real vulnerability.
