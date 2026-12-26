Hi, I'm Sudhanshu Shekhar. I build backend and full-stack applications in Java 21, Spring Boot, PostgreSQL, Kafka, and React/TypeScript.

Connect: [LinkedIn](https://www.linkedin.com/in/sudhanshu-shekhar-b357003b6/)

### Projects

- **[CloudPilot](https://github.com/sudhanshushekar898/cloudpilot)** — Monitoring, alerting, and incident triage platform built as a modular monolith (`Spring Boot 3.5`, `PostgreSQL`, `React`, `TypeScript`).
  - *Key trade-offs:* JDBC batch inserts + `DISTINCT ON`/`date_bin` for time-series queries instead of JPA; PostgreSQL `tsvector` full-text search over runbooks instead of `pgvector` embeddings; dependency-graph alert grouping with optimistic locking (`@Version`) and rule-based fallback when no LLM key is configured.
  - *Ops:* Prometheus metrics on a separate management port, Grafana dashboard, k6 load baseline, and SHA-tagged GHCR deploys behind Caddy.

- **[Ledgerly](https://github.com/sudhanshushekar898/ledgerly)** — Event-driven digital wallet (`Spring Boot 3.5`, `PostgreSQL`, `Apache Kafka`, `React 19`).
  - *Key trade-offs:* Constraint-enforced double-entry ledger, ordered row locks for deadlock-free transfers, idempotency keys, and a transactional outbox using `FOR UPDATE SKIP LOCKED` + pipelined Kafka sends with DLT and SSE notifications; benchmarked with Gatling.

- **[RecruitFlow](https://github.com/sudhanshushekar898/recruitflow)** — Agency ATS and interview scheduling workspace (`Spring Boot 3.5`, `PostgreSQL 16`, `React 19`).
  - *Key trade-offs:* Enforced application pipeline state machine, PostgreSQL transaction-scoped advisory locks to prevent interviewer double-booking, blind feedback, and RS256 JWT + rotating refresh tokens with reuse detection.

Across all three projects, module boundaries are verified with **ArchUnit**, persistence and migrations run against real containers via **Testcontainers** + **Flyway**, and builds enforce **JaCoCo** coverage gates in GitHub Actions.
