# Architecture Decision Records

Each file records one significant decision: the context, the options compared, the choice, and its consequences. Copy [`0000-template.md`](0000-template.md) to start a new one, number it in order, and link it from the pull request that implements it.

**When to write one**: the decision is hard to reverse, alternatives were seriously compared, or someone could ask "why this way?".

## Index

| ADR | Title | Phase | Status |
|---|---|---|---|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | 0 | Accepted |
| [0002](0002-pessimistic-locking-for-borrowing.md) | Pessimistic locking when borrowing a book | v1.0 | Accepted |
| [0003](0003-server-owned-ids-and-dedicated-update-endpoint.md) | Server-owned identifiers and a dedicated update endpoint | v1.0 | Accepted |
| 0004 | Flyway migrations and `ddl-auto: validate` | 1 | Planned |
| 0005 | Containers: multi-stage builds, compose, and where cover images are stored | 1 | Planned |
| 0006 | CI with GitHub Actions rather than Jenkins | 1 | Planned |
| 0007 | Testing strategy: Testcontainers (PostgreSQL) rather than H2 for integration tests | 1 | Planned |
| 0008 | `Book` / `BookCopy` model and data migration strategy | 2 | Planned |
| 0009 | Exchange lifecycle as an explicit state machine | 3 | Planned |
| 0010 | One active exchange per copy, enforced by the database | 3 | Planned |
| 0011 | Meeting privacy: city and area only, free-text meeting place | 3 | Planned |
| 0012 | Trust score: formula, smoothing and penalties | 4 | Planned |
| 0013 | Authentication: homemade JWT or Keycloak | 5 | Planned |
| 0014 | Domain events: in-process events and outbox, then Kafka or not | 6 | Planned |
| 0015 | Observability stack: Micrometer, Prometheus, Grafana | 7 | Planned |
| 0016 | Deployment target | 7 | Planned |
| 0017 | Kubernetes (only if done) | 7 | Planned |

## Tips for writing a good ADR

- Write the **context** before thinking about the solution; if it is hard to write, the problem is not clear yet.
- Always list "do nothing" as an option: it is the honest baseline.
- State the **costs** of the chosen option, not only its advantages.
- Say **when to revisit** the decision.
- Keep it to one page. A long ADR usually hides several decisions: split it.
