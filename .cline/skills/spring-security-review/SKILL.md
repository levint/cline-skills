---
name: spring-security-review
description: Use this skill to perform a full-project security review of a Spring Boot microservice. Triggers on phrases like "security review", "OWASP scan", "check this project for vulnerabilities", "review for security issues", "run a security audit", or "scan for Spring Boot security problems". Scans source files, configuration, and build descriptors against OWASP Top 10:2025 with Spring Boot-specific patterns and produces a structured findings report.
---

# Spring Boot Security Review

Perform a thorough static security review of the entire Spring Boot project against OWASP Top 10:2025. Follow the protocol below exactly.

---

## Step 1 — Orient

1. Locate the project root by finding `pom.xml` or `build.gradle`/`build.gradle.kts`.
2. Confirm Spring Boot is present by checking for `spring-boot-starter` in the build descriptor.
3. Extract the Spring Boot version — record it in the report header.
4. If no Spring Boot project is found, tell the user and stop.
5. If the project has more than 200 Java source files, warn the user and offer to scan one layer at a time (config → controllers → services → repositories). Otherwise proceed with a full scan.

---

## Step 2 — Inventory the Surface Area

Enumerate and count files in each category. Record the totals in the report header.

| Category | Glob patterns |
|---|---|
| Controllers | `*Controller.java`, `*Resource.java`, `*RestController.java` |
| Security config | `*SecurityConfig*.java`, `*WebSecurity*.java`, `*FilterChain*.java`, `*SecurityConfiguration*.java` |
| Services | `*Service.java`, `*ServiceImpl.java` |
| Repositories | `*Repository.java`, `*Dao.java` |
| Exception handlers | `*ExceptionHandler*.java`, `*ControllerAdvice*.java` |
| App config | `application.yml`, `application.properties`, `application-*.yml`, `application-*.properties`, `bootstrap.yml` |
| Build descriptors | `pom.xml`, `build.gradle`, `build.gradle.kts`, `settings.gradle` |

---

## Step 3 — OWASP Top 10:2025 Sweep

Work through each category in order. For each one:
- Read the relevant files identified in Step 2.
- Apply the patterns documented in `docs/owasp-spring-mapping.md`.
- Record every finding using the template in `templates/security-review-report.md`.
- If a category has no relevant surface area in this project, note it explicitly as **Not Applicable** in the report.

Categories to sweep, in order:
1. A01:2025 — Broken Access Control
2. A02:2025 — Security Misconfiguration
3. A03:2025 — Software Supply Chain Failures
4. A04:2025 — Cryptographic Failures
5. A05:2025 — Injection
6. A06:2025 — Insecure Design
7. A07:2025 — Authentication Failures
8. A08:2025 — Software or Data Integrity Failures
9. A09:2025 — Security Logging and Alerting Failures
10. A10:2025 — Mishandling of Exceptional Conditions

---

## Step 4 — Emit Findings

For each finding, produce one block using the format in `templates/security-review-report.md`. Be specific:
- Quote the exact offending line(s) from the file.
- Reference the file path and line number.
- State the risk in one sentence (what can be exploited and what the impact is).
- Provide a concrete remediation — a corrected code snippet or config value, not a generic suggestion.

Score severity using `docs/severity-guide.md`.

---

## Step 5 — Summarize

After all findings:
1. Fill in the summary table (count per severity).
2. Assign an overall posture: **Clean** (zero High/Critical), **Needs Attention** (1+ Medium/High), or **High Risk** (1+ Critical).
3. List the top 3 findings by severity and exploitability as priorities.
4. Recommend concrete next steps, for example:
   - Run `mvn dependency-check:check` or `gradle dependencyCheckAnalyze` for A03.
   - Integrate OWASP Dependency-Check into the CI pipeline.
   - Enable Spring Security's security headers (`headers().frameOptions()`, `hsts()`).
   - Move secrets to a secrets manager (Vault, AWS Secrets Manager) and remove from `application.yml`.
