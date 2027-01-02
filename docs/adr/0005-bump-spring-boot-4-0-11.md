# 0005 — Bump Spring Boot to 4.0.11

- Date: 2027-01-01
- Status: Accepted

## Context
Spring published advisories on 2026-12-17 for Spring Framework: [CVE-2026-123897](https://spring.io/security/cve-2026-123897) (High, 7.0.0–7.0.10.1, fixed 7.0.11), [CVE-2026-59451](https://spring.io/security/cve-2026-59451), [CVE-2026-123896](https://spring.io/security/cve-2026-123896) and [CVE-2026-123889](https://spring.io/security/cve-2026-123889) (Medium, 7.0.0–7.0.11, fixed 7.0.12). Boot 4.0.9 manages Framework 7.0.10, so our version is in range. No vulnerable usage (direct field binding, content-version static resources, FreeMarker, PDF views) was found in the code. Boot 4.0.11 manages Framework 7.0.12 and pgjdbc 42.7.15 ([BOM](https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/4.0.11/spring-boot-dependencies-4.0.11.pom)).

## Decision
Set the `spring-boot-starter-parent` version to 4.0.11 (same minor). Remove the `postgresql.version` override from ADR 0004, because Boot now manages 42.7.15.

## Consequences
- Low risk: a patch release. It also brings Jetty 12.1.16, Log4j 2.25.6 and Micrometer 1.16.10.
- Unit tests pass on JDK 21. Testcontainers integration tests and the JDK 25 build were not run locally (no Docker, only JDK 21), so CI is the gate.
- Release notes on GitHub could not be read (403). Managed versions were taken from the BOM.
