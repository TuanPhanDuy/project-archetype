# Tech radar

Shared, dated knowledge for the agents: what's current, what's risky, what to adopt. Refreshed daily; merged only after human review.

**Last checked:** 2026-12-18

## Action needed (security)

- CVE-2026-47834 — Spring Data JPA 4.0.0–4.0.6 (Boot 4.0.7 ships 4.0.6) sort-expression validation bypass, Medium — fixed in Spring Data JPA 4.0.7 (Boot 4.0.8+); we bump to Boot 4.0.9; services on Boot 4.0.7 get the same bump (iam-service included, needs 4.0.10 anyway, see below) — [advisory](https://spring.io/security/cve-2026-47834) (2026-08-20), [Boot 4.0.8](https://github.com/spring-projects/spring-boot/releases/tag/v4.0.8).
- Spring Security CVE-2026-59273 (Medium since the 2026-11-23 update, SpEL RCE via `ELRequestMatcher` binding, 7.0.0–7.0.8) and CVE-2026-59330/59331 (High, WebAuthn/RSocket) — fixed in 7.0.9 (Boot 4.0.10). Archetype has no Spring Security: not affected. iam-service (Boot 4.0.7, OAuth2 starters) is affected and needs Boot 4.0.10+; exploitability not assessed — [advisory](https://spring.io/security/cve-2026-59273), [Boot 4.0.10](https://github.com/spring-projects/spring-boot/releases/tag/v4.0.10) (2026-11-19).
- CVE-2026-114938 "Java4Shell" — Base64 intrinsic memory corruption, RCE on x86-64 with AVX-512 VBMI (ARM64 not affected), CVSS 8.1; JDK 25 ≤ 25.0.5.0.3 affected, fixed in 25.0.5.1 — JVM images pinned to `eclipse-temurin:25.0.5.1_2` (ADR 0003); native images stay on GraalVM `:25` until a 25.0.5.1 build exists; interim flag `-XX:-UseBASE64Intrinsics` — [Tenable FAQ](https://www.tenable.com/blog/java4shell-cve-2026-114938-frequently-asked-questions-about-openjdk-rce-vulnerability), [RHSA-2026:100573](https://access.redhat.com/errata/RHSA-2026:100573) (2026-11-18).
- CVE-2026-114938 also affects the JDK 17 and 21 lines (fixed in 17.0.21.1 and 21.0.13.1): any image on those lines needs its own fixed build. Accepted local-dev gaps in services: Kafka Connect `apache/kafka:3.7.0` (Temurin 21, search-service compose) and Flink `apache/flink:1.20.1-…-java17` (ingestion-service compose) — [Tenable FAQ](https://www.tenable.com/blog/java4shell-cve-2026-114938-frequently-asked-questions-about-openjdk-rce-vulnerability).
- Oracle Java SE CPU (Oct 2026): JDK 25.0.5 fixes 55 vulns; 25.0.5.0.3 has a further security alert fix — superseded by 25.0.5.1 above — [Oracle 25.0.5.0.3 notes](https://www.oracle.com/uk/java/technologies/javase/25-0-5-0-3-relnotes.html) (2026-10-24).
- PostgreSQL 2026-11-12 update (18.7, 17.12, …) — we use `postgres:17-alpine` (floating tag): re-pull to get 17.12; CVE list not verified — [postgresql.org](https://www.postgresql.org/support/security/) (2026-11-12).
- pgjdbc CVE-2026-107314 (requireAuth, 42.7.11–42.7.13) and CVE-2026-107315 (padding leak, 42.7.4–42.7.13) — fixed in 42.7.14, which Boot 4.0.9 manages: covered (now pinned to 42.7.15, see below) — [GHSA-rhp9-mr79-r74h](https://github.com/pgjdbc/pgjdbc/security/advisories/GHSA-rhp9-mr79-r74h), [GHSA-f64h-wr5q-3qf3](https://github.com/pgjdbc/pgjdbc/security/advisories/GHSA-f64h-wr5q-3qf3) (2026-10-07).
- pgjdbc GHSA-hggc-j2qh-988m (CVE-2026-107313, <42.7.6) — not affected, Boot 4.0.9 manages 42.7.14 — [advisory](https://github.com/pgjdbc/pgjdbc/security/advisories/GHSA-hggc-j2qh-988m) (2026-10-07).
- pgjdbc <=42.7.14: six High CVEs (CVE-2026-134841–134845, 134848; three let quoted input run as SQL) plus 8 Low/Moderate, fixed in 42.7.15; archetype pins `postgresql.version` 42.7.15 (ADR 0004); every service on pgjdbc needs the same pin — [pgjdbc advisories](https://github.com/pgjdbc/pgjdbc/security/advisories) (2026-11-23, read 2026-12-04).
- pgjdbc GHSA-hcjv-f5jh-r55v (Low, unbounded SSL cert file read, <=42.7.15, no patch yet, rechecked 2026-12-04): never take `sslrootcert`/`sslcert` paths from untrusted input; set `loginTimeout` — [advisory](https://github.com/pgjdbc/pgjdbc/security/advisories/GHSA-hcjv-f5jh-r55v) (2026-10-15).

## Stack baseline

| Tech | We use | Latest stable | Note |
|------|--------|---------------|------|
| Java | 25 | 25.0.5 (CPU Oct 2026) | [Oracle](https://www.oracle.com/uk/java/technologies/javase/25-0-5-0-3-relnotes.html) |
| Spring Data JPA | managed (4.0.8) | 4.0.8 | Past CVE-2026-47834 fix (4.0.7). |
| Spring Boot (parent) | 4.0.9 | 4.0.11 / 4.1.4 / 4.2.1 | 4.0.10 fixes Spring Security CVE-2026-59273 (see Action needed), nothing else we use; 4.0.11 has no linked advisory; 4.1 / 4.2 are minor upgrades, not done; [Maven Central](https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot/maven-metadata.xml) (4.0.11 / 4.1.4 / 4.2.1 published 2026-12-17) |
| springdoc-openapi | 3.0.3 | 3.3.0 | Minor upgrade, not done; dependabot PR #33 (to 3.2.1) open; [Maven Central](https://repo.maven.apache.org/maven2/org/springdoc/springdoc-openapi-starter-webmvc-ui/) (3.3.0 published 2026-12-12). |
| Flyway | managed by Boot (11.14.1) | 13.15.0 | Upgrade with Boot, not alone. |
| PostgreSQL JDBC | 42.7.15 (pinned) | 42.7.15 | Overrides Boot-managed 42.7.14; see Action needed. |
| Micrometer / tracing | managed | 1.18.1 / 1.8.1 | Boot 4.0.9 ships 1.16.8 / 1.6.8. |
| OpenTelemetry OTLP exporter | managed by Boot (1.55.0) | 1.69.1 | Minor upgrades, not done; upgrade with Boot or override `opentelemetry.version`; [Maven Central](https://repo.maven.apache.org/maven2/io/opentelemetry/opentelemetry-exporter-otlp/maven-metadata.xml) (2026-12-18). |
| Mockito | 5.20.0 | 5.25.0 | Minor. |
| Postgres image | 17-alpine | 17.12 | See Action needed. |

Source for "latest": versions-maven-plugin report and [Maven Central](https://repo.maven.apache.org/maven2/), 2026-12-18.

## Adopt (new features worth using)

_None recorded yet._

## Avoid / deprecated

- Never trust `Forwarded` / `X-Forwarded-*` from clients: the edge proxy must strip both; Boot 4.2 adds `server.request.header.forwarded.*` (a minor upgrade, not done) — [Spring blog](https://spring.io/blog/2026/12/17/forwarded-headers-safer-defaults) (2026-12-17).
- PostgreSQL 14 reaches end of life 2026-11-12 — do not target it — [postgresql.org](https://www.postgresql.org/support/security/).

## Changelog

- 2026-11-14 — Boot 4.0.7→4.0.9 for CVE-2026-47834; added Java CPU and Postgres notes. Not checked (sources unreachable/time): springdoc, Flyway, Testcontainers, GraalVM, OTel advisories, GitHub Actions, Claude Code changelog.
- 2026-11-15 — Checked spring.io/security (newest entries 2026-08-20, none new) and pgjdbc GHSAs: all covered by Boot 4.0.9, no pom change. Not checked: Flyway, Testcontainers, GraalVM, OTel advisories, GitHub Actions, Claude Code changelog.
- 2026-11-16 — spring.io/security (still newest 2026-08-20), pgjdbc GHSAs and Boot releases (4.0.9 / 4.1.2 still latest) checked: only new item is pgjdbc GHSA-hggc-j2qh-988m, not affected; no pom change. Not checked: as 2026-11-15, plus postgresql.org (domain blocked).
- 2026-11-20 — spring.io/security: 8 new advisories (2026-11-19), incl. Spring Security CVE-2026-59273; archetype not affected, no pom change.
- 2026-11-21 — Java4Shell (CVE-2026-114938): JVM images pinned to Temurin 25.0.5.1+2; GraalVM CE 25.0.5.1 not yet published.
- 2026-11-22 — spring.io/security (newest still 2026-11-19), pgjdbc GHSAs (newest 2026-10-15) and Boot releases (4.0.10 / 4.1.3 / 4.2.0 confirmed latest): no new advisory, no pom change. Not checked: postgresql.org (blocked), Flyway, Testcontainers, GraalVM, OTel advisories, GitHub Actions, Claude Code changelog.
- 2026-12-03 — spring.io/security (newest still 2026-11-19), Boot releases (4.0.10 / 4.1.3 / 4.2.0 latest) and pgjdbc GHSAs checked: pgjdbc 42.7.15 fixes two High CVEs, pinned in pom (ADR 0004). Not checked: postgresql.org, Flyway, Testcontainers, GraalVM, OTel advisories, GitHub Actions, Claude Code changelog.
- 2026-12-04 — pgjdbc GHSA list re-read: 42.7.15 fixes six High CVEs (not two), incl. three SQL-injection-class; pin unchanged. spring.io/security (newest 2026-11-19) and Maven Central (Boot 4.0.10/4.1.3/4.2.0, pgjdbc 42.7.15 latest) checked, nothing new. Claude Code changelog read to 2.1.336 (2026-12-03): no change for agents here. Not checked: postgresql.org, NVD (blocked), Flyway, Testcontainers, GraalVM, OTel advisories, GitHub Actions; Jev source check (openrouter.ai blocked).
- 2026-12-05 to 2026-12-08 — spring.io/security (newest 2026-11-19; Spring AI/Vault/Data Elasticsearch entries checked, no service uses them), Maven Central (Boot 4.0.10/4.1.3/4.2.0, pgjdbc 42.7.15, Spring Security 7.2.0) and [Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) (to 2.1.339) checked daily: nothing new, no pom change. Not checked: same gaps as 2026-12-09.
- 2026-12-09 to 2026-12-10 — Same sources rechecked ([spring.io/security](https://spring.io/security) newest 2026-11-19; Maven Central unchanged; Claude Code to 2.1.341): nothing new, no pom change. Not checked: pgjdbc GHSAs/GitHub advisory API (403), postgresql.org, NVD, osv.dev, openrouter.ai (blocked, so no Jev check); Flyway, Testcontainers, GraalVM, OTel, GitHub Actions advisories.
- 2026-12-11 — [spring.io/security](https://spring.io/security) (newest 2026-11-19), Maven Central (Boot 4.0.10/4.1.3/4.2.0, pgjdbc 42.7.15 unchanged; Flyway 13.14.0) and [Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) (to 2.1.345) checked: no new advisory, no pom change. Not checked: GitHub advisories (403), postgresql.org, NVD, osv.dev, Adoptium, openrouter.ai (blocked, so no Jev check); advisories for Flyway, Testcontainers, GraalVM, OTel, GitHub Actions.
- 2026-12-12 — versions-maven-plugin report rerun; [spring.io/security](https://spring.io/security) (newest 2026-11-19), [Maven Central](https://repo.maven.apache.org/maven2/) (Boot 4.0.10/4.1.3/4.2.0, pgjdbc 42.7.15 unchanged; OTLP exporter 1.69.0) and [Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) (to 2.1.346) checked: no new advisory, no pom change. Not checked: GitHub advisories (403), postgresql.org, NVD, osv.dev, Adoptium, openrouter.ai (blocked, so no Jev check); advisories for Flyway, Testcontainers, GraalVM, OTel, GitHub Actions.
- 2026-12-13 — versions-maven-plugin report rerun; [spring.io/security](https://spring.io/security) (newest 2026-11-19), [Maven Central](https://repo.maven.apache.org/maven2/) (Boot 4.0.10/4.1.3/4.2.0, pgjdbc 42.7.15 unchanged; springdoc 3.3.0 new, minor) and [Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) (still 2.1.346) checked: no new advisory, no pom change. OTLP row corrected to Boot-managed. Not checked: GitHub advisories (403), postgresql.org, NVD, osv.dev, Adoptium, openrouter.ai (blocked, so no Jev check); advisories for Flyway, Testcontainers, GraalVM, OTel, GitHub Actions.
- 2026-12-14 to 2026-12-16 — versions-maven-plugin report rerun daily (unchanged); [spring.io/security](https://spring.io/security) (newest 2026-11-19), [Maven Central](https://repo.maven.apache.org/maven2/) (Boot 4.0.10/4.1.3/4.2.0, pgjdbc 42.7.15, springdoc 3.3.0 unchanged) and [Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) (to 2.1.348, nothing for agents here) checked: no new advisory, no pom change. Not checked: same gaps as 2026-12-13.
- 2026-12-17 — versions-maven-plugin report rerun; [spring.io/security](https://spring.io/security) (newest 2026-11-19), [Maven Central](https://repo.maven.apache.org/maven2/) (Boot 4.0.10/4.1.3/4.2.0, pgjdbc 42.7.15 unchanged; Flyway 13.15.0 new, minor; major vs our Boot-managed 11.14.1) and [Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) (to 2.1.351, nothing for agents here) checked: no new advisory, no pom change. Not checked: same gaps as 2026-12-13.
- 2026-12-18 — versions-maven-plugin report rerun; [spring.io/security](https://spring.io/security) (newest still 2026-11-19), [Maven Central](https://repo.maven.apache.org/maven2/) (Boot 4.0.11/4.1.4/4.2.1 and Spring Security 7.0.10 new 2026-12-17, no linked advisory; pgjdbc 42.7.15 unchanged) and [Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) (to 2.1.352, nothing for agents here) checked: no new advisory, no pom change. Forwarded-headers hardening noted under Avoid. Not checked: same gaps as 2026-12-13.
