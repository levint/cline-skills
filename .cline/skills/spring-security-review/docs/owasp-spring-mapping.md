# OWASP Top 10:2025 — Spring Boot Pattern Mapping

Reference document for the `spring-security-review` skill. For each OWASP category, this lists the concrete Spring Boot code and configuration patterns to look for during a project scan.

---

## A01:2025 — Broken Access Control

**Files to check:** Controllers, Security config, Services

| Pattern | What to look for |
|---|---|
| Missing method-level security | Endpoints in `@RestController` classes that lack `@PreAuthorize`, `@Secured`, or `@RolesAllowed` and are not explicitly listed as `permitAll()` in the security filter chain |
| Overly broad `permitAll()` | `http.authorizeHttpRequests().anyRequest().permitAll()` or `requestMatchers("/**").permitAll()` |
| IDOR via path variable | `@GetMapping("/{id}")` handlers that fetch resources by ID without verifying the authenticated user owns that resource |
| Unrestricted CORS | `@CrossOrigin` without specifying `origins`, or `@CrossOrigin(origins = "*")` on sensitive endpoints |
| Missing `@EnableMethodSecurity` | Security config that never enables method-level security, making all `@PreAuthorize` annotations silently ignored |
| Direct object reference in query | Repository calls like `findById(id)` in a service that never validates ownership against the principal |

---

## A02:2025 — Security Misconfiguration

**Files to check:** Security config, `application.yml`/`.properties`, `pom.xml`/`build.gradle`

| Pattern | What to look for |
|---|---|
| Actuator fully exposed | `management.endpoints.web.exposure.include=*` without corresponding security rules |
| Actuator on main port | `management.server.port` not set (actuator shares the app port) with sensitive endpoints enabled (`shutdown`, `env`, `heapdump`) |
| CSRF disabled | `csrf().disable()` or `.csrf(AbstractHttpConfigurer::disable)` — flag unless the app is a stateless REST API with JWT and this is documented |
| Permissive CORS | `config.addAllowedOrigin("*")` in a `CorsConfigurationSource` bean |
| H2 console enabled | `spring.h2.console.enabled=true` in a non-dev profile or without profile guard |
| Debug mode | `spring.security.debug=true`, `logging.level.org.springframework.security=DEBUG` in non-dev config |
| Default error detail | `server.error.include-message=always` or `server.error.include-stacktrace=always` |
| Missing security headers | No `.headers()` configuration in the filter chain (missing HSTS, frame-options, content-type-options) |

---

## A03:2025 — Software Supply Chain Failures

**Files to check:** `pom.xml`, `build.gradle`, `build.gradle.kts`, `settings.gradle`

| Pattern | What to look for |
|---|---|
| Unpinned versions | Dependencies declared without explicit versions and no BOM (Bill of Materials) to pin them |
| Version ranges | Version specs like `[1.0,)`, `(,2.0]`, or `+` in Gradle — allows unintended upgrades |
| No dependency verification | Absence of Gradle's `verification-metadata.xml` or Maven Enforcer plugin for checksum verification |
| No CVE scanning plugin | Neither `org.owasp:dependency-check-maven` nor `org.owasp.dependencycheck` Gradle plugin present |
| Unofficial or forked artifacts | GroupIds that are not the canonical publisher (e.g., a fork of a popular library under an unknown group) |
| Snapshot dependencies in production config | `-SNAPSHOT` versions used outside of `<scope>test</scope>` or dev-only modules |
| Repositories beyond Maven Central | Additional `<repository>` entries in `pom.xml` or `repositories {}` blocks in Gradle pointing to unofficial sources |

---

## A04:2025 — Cryptographic Failures

**Files to check:** All Java sources, `application.yml`/`.properties`

| Pattern | What to look for |
|---|---|
| Weak hash algorithms | `MessageDigest.getInstance("MD5")`, `MessageDigest.getInstance("SHA-1")`, `"DES"`, `"RC4"` in `Cipher.getInstance()` |
| `NoOpPasswordEncoder` | `PasswordEncoder passwordEncoder() { return NoOpPasswordEncoder.getInstance(); }` |
| Hardcoded secrets | Literal strings for `jwt.secret`, `spring.security.oauth2.client.registration.*.client-secret`, API keys, or encryption keys in any `.yml`/`.properties` file or Java source |
| Plaintext JWT secret | A short or human-readable `jwt.secret` value (should be a base64-encoded 256-bit+ random value) |
| Missing Secure/HttpOnly on cookies | `CookieSerializer` or `HttpSession` config that does not set `setSecureCookies(true)` and `setUseHttpOnlyCookies(true)` |
| Static IV in encryption | A hardcoded byte array used as IV/nonce for `Cipher` operations |
| Disabled TLS verification | `TrustAllCerts`, `X509TrustManager` that accepts everything, or `setSSLSocketFactory` with a permissive trust manager in `RestTemplate`/`WebClient` config |

---

## A05:2025 — Injection

**Files to check:** Repositories, Services, Controllers

| Pattern | What to look for |
|---|---|
| JPQL/HQL string concatenation | `@Query("SELECT u FROM User u WHERE u.name = '" + name + "'")` or `entityManager.createQuery("... " + userInput)` |
| Native SQL with concatenation | `@Query(value = "SELECT * FROM users WHERE name = '" + name + "'", nativeQuery = true)` |
| `JdbcTemplate` concatenation | `jdbcTemplate.query("SELECT * FROM t WHERE id = " + id, ...)` |
| `NamedParameterJdbcTemplate` misuse | Using string format/concat instead of `MapSqlParameterSource` |
| OS command injection | `Runtime.getRuntime().exec(userInput)`, `ProcessBuilder(userInput.split(" "))` |
| SpEL injection | `@PreAuthorize` expressions or `@Value` expressions built from user-controlled strings; `ExpressionParser.parseExpression(userInput)` |
| LDAP injection | `LdapTemplate` queries built with unescaped user input |
| Log injection | Logging user-supplied values directly without sanitization: `log.info("User: " + username)` where username is from request |

---

## A06:2025 — Insecure Design

**Files to check:** Controllers, Services, `application.yml`/`.properties`

| Pattern | What to look for |
|---|---|
| Missing input validation | `@RequestBody` parameters without `@Valid` or `@Validated`; no `@NotNull`, `@Size`, `@Pattern` constraints on DTOs |
| Mass assignment | `@RequestBody` bound directly to a JPA `@Entity` class instead of a dedicated DTO |
| No file upload size limit | `spring.servlet.multipart.max-file-size` and `spring.servlet.multipart.max-request-size` not configured |
| No rate limiting | Authentication endpoints (`/login`, `/register`, `/reset-password`) with no rate-limiting filter or annotation |
| Sensitive data in URL | `@GetMapping` endpoints that accept passwords, tokens, or PII as `@RequestParam` (appears in logs and browser history) |
| Business logic in controller | Complex authorization or business rules implemented in `@RestController` methods rather than a dedicated service layer |

---

## A07:2025 — Authentication Failures

**Files to check:** Security config, Controllers, Services, `application.yml`/`.properties`

| Pattern | What to look for |
|---|---|
| Weak session timeout | `server.servlet.session.timeout` not set or set to a very long duration (>30 minutes for sensitive apps) |
| No account lockout | No `UserDetailsService` logic or filter that limits failed login attempts |
| JWT without expiry | JWT creation that omits `.setExpiration()` or sets a far-future date |
| JWT `none` algorithm accepted | JWT parsing that does not explicitly restrict the allowed algorithms (should use `allowedAlgorithms()` or equivalent) |
| Insecure password reset | Token-based reset flows without token expiry, single-use enforcement, or rate limiting |
| Remember-me with weak key | `rememberMe().key("changeit")` or any static, short, or guessable key |
| OAuth2 state parameter ignored | Custom OAuth2 flows that do not validate the `state` parameter (CSRF on OAuth) |

---

## A08:2025 — Software or Data Integrity Failures

**Files to check:** All Java sources, Controllers, Config

| Pattern | What to look for |
|---|---|
| Unsafe deserialization | `@JsonTypeInfo(use = Id.CLASS)` or `use = Id.MINIMAL_CLASS` on fields that accept external input — allows gadget-chain attacks |
| Polymorphic deserialization | `ObjectMapper` with `enableDefaultTyping()` or `activateDefaultTyping()` enabled globally |
| Missing `@Valid` on deserialized input | `@RequestBody MyDto dto` without `@Valid` — constraints on the DTO are never enforced |
| Unsigned webhook payloads | Webhook handler endpoints that process incoming payloads without verifying an HMAC signature |
| Deserialization from untrusted source | `ObjectInputStream.readObject()` called on data from an HTTP request, message queue, or file upload |
| No integrity check on downloaded artifacts | Code that downloads JARs, scripts, or config at runtime without verifying checksums |

---

## A09:2025 — Security Logging and Alerting Failures

**Files to check:** All Java sources, Security config, Exception handlers

| Pattern | What to look for |
|---|---|
| Auth events not logged | `AuthenticationSuccessHandler` and `AuthenticationFailureHandler` not implemented or not logging events |
| Sensitive data in logs | `log.info("Password: {}", password)`, `log.debug("Token: {}", token)`, or similar with credentials/PII |
| Silent exception swallowing | `catch (Exception e) { }` or `catch (Exception e) { return null; }` with no log statement |
| No MDC correlation | Security-sensitive operations (login, permission check, data access) without an MDC trace/correlation ID in log output |
| Generic error responses without internal logging | `@ExceptionHandler` that returns a 500 to the client but never logs the underlying exception |
| Missing audit trail | Mutations to sensitive entities (user roles, payment info) with no audit log entry |

---

## A10:2025 — Mishandling of Exceptional Conditions

**Files to check:** All Java sources, Controllers, Exception handlers, `application.yml`

| Pattern | What to look for |
|---|---|
| Stack trace in HTTP response | `server.error.include-stacktrace=always` or `ALWAYS` in any active profile's config |
| Bare catch-all | `catch (Exception e) { }` that swallows the error without logging or rethrowing |
| Null return from security methods | Methods that perform auth/authz returning `null` instead of throwing, causing NPE later in the call chain |
| Unchecked cast after deserialization | `(MyType) session.getAttribute("user")` without null check or ClassCastException handling |
| Error path exposes internals | `@ExceptionHandler` that includes `e.getMessage()` directly in the HTTP response body (may leak internal paths, queries, or class names) |
| Partial failure leaves inconsistent state | Service methods with multiple write operations and no transaction rollback on failure (`@Transactional` missing or rollbackFor not set) |
