# Spring Boot Security Review — {{project-name}}

**Date:** {{date}}
**Reviewer:** Cline (spring-security-review skill)
**OWASP Edition:** Top 10:2025

---

## Project Inventory

| Item | Value |
|---|---|
| Project root | `{{root-path}}` |
| Build system | Maven / Gradle |
| Spring Boot version | {{spring-boot-version}} |
| Java source files scanned | {{java-file-count}} |
| Config files scanned | {{config-file-count}} |
| Build descriptor(s) | {{build-file-names}} |

---

## Findings

> One block per finding. Remove this instruction line before delivering the report.
> Copy the block below for each finding found. If a category has no findings, use the "Not Applicable" note.

---

### [{{SEVERITY}}] {{A0X:2025}} — {{Short Title}}

- **File:** [`{{path/to/File.java}}:{{line}}`]({{path/to/File.java}})
- **Evidence:**
  ```java
  // paste the offending line(s) here
  ```
- **Risk:** {{One sentence: what can be exploited and what the impact is.}}
- **Remediation:**
  ```java
  // paste the corrected code or config value here
  ```

---

<!-- Repeat the block above for each finding -->

<!-- If a category has no findings, add a line like: -->
<!-- **A03:2025 — Software Supply Chain Failures:** Not applicable — no build descriptor present / no relevant surface area found. -->

---

## Summary

### Findings by Severity

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 0 |
| Info | 0 |
| **Total** | **0** |

### OWASP Coverage

| Category | Status | Findings |
|---|---|---|
| A01 — Broken Access Control | Scanned / Not Applicable | 0 |
| A02 — Security Misconfiguration | Scanned / Not Applicable | 0 |
| A03 — Software Supply Chain Failures | Scanned / Not Applicable | 0 |
| A04 — Cryptographic Failures | Scanned / Not Applicable | 0 |
| A05 — Injection | Scanned / Not Applicable | 0 |
| A06 — Insecure Design | Scanned / Not Applicable | 0 |
| A07 — Authentication Failures | Scanned / Not Applicable | 0 |
| A08 — Software or Data Integrity Failures | Scanned / Not Applicable | 0 |
| A09 — Security Logging and Alerting Failures | Scanned / Not Applicable | 0 |
| A10 — Mishandling of Exceptional Conditions | Scanned / Not Applicable | 0 |

---

## Overall Posture

**[Clean / Needs Attention / High Risk]**

> - **Clean** — zero Critical or High findings
> - **Needs Attention** — one or more Medium or High findings
> - **High Risk** — one or more Critical findings

---

## Top 3 Priorities

1. **{{Finding title}}** — {{one sentence on why this is the highest priority}}
2. **{{Finding title}}** — {{one sentence}}
3. **{{Finding title}}** — {{one sentence}}

---

## Recommended Next Steps

- [ ] Run `mvn dependency-check:check` (or `gradle dependencyCheckAnalyze`) and review the HTML report for known CVEs (addresses A03).
- [ ] Integrate OWASP Dependency-Check into the CI pipeline as a quality gate.
- [ ] Move all secrets from `application.yml` to a secrets manager (HashiCorp Vault, AWS Secrets Manager, or environment variables injected at deploy time).
- [ ] {{Add any project-specific recommendations identified during the review.}}
