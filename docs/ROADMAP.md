# Folio 2.0 – Roadmap

> Working document. Each phase is cut into **vertical slices**: a business need, then data model, backend, API, Angular, tests and documentation. Every non-trivial technical choice is recorded as an **ADR** in [`docs/adr/`](adr/README.md).
>
> Estimates are in **working days of 4–5 focused hours**. They are rough: re-estimate after Phase 1, when you know your real speed.

---

## 1. Vision

Folio 1.0 started from a public tutorial and was then audited and hardened (see the v1.0 release). Its model is simple: a user owns a `Book`, and another user borrows it instantly.

Folio 2.0 is a community platform for sharing **physical books between members who do not know each other**. That raises problems the tutorial never modelled:

- A book title is not a physical copy: several members can own the same title.
- A loan is an agreement between two people, not a database row: someone requests, the owner accepts, the book changes hands, the book comes back.
- Why lend a book to a stranger? Trust has to be built and shown (reputation).
- Members need to arrange a hand-over without exposing their address.

---

## 2. Principles (the "why" behind this plan)

1. **Business justification first.** A technology enters the project only when a real need calls for it. Kafka, Keycloak and Kubernetes each get an ADR that states the need, the alternatives, the cost, and what we would do without them.
2. **Vertical slices, not layers.** One slice = one business capability, finished end to end (database, backend, API, Angular, tests, docs). The application always stays runnable.
3. **Analyse before coding.** Every slice starts with the checklist in section 5.2. Writing the analysis is part of the work.
4. **Tests travel with the feature.** Business rules are tested first (state transitions, ownership, concurrency, score formula). Coverage numbers are a by-product, not a goal.
5. **Decisions are written down.** If you could be asked "why did you do it this way?", there is an ADR.
6. **Every phase ends with something demonstrable**: a tag, release notes and an updated README.
7. **Small, reviewable changes**: one branch per slice, small commits, Conventional Commits.

---

## 3. Starting point: Folio 1.0

What exists (after the v1.0 fixes):

- Spring Boot 3, Spring Security 6 with JWT, JPA/Hibernate, PostgreSQL.
- Angular front end with a client generated from the OpenAPI spec.
- Model: `User`, `Book` (it is really a copy: owner, shareable, archived, cover path), `BookTransactionHistory` (two booleans: `returned`, `returnApproved`), `Feedback` (rates the book, not the person).
- Docker Compose with PostgreSQL and MailDev only.
- Pessimistic lock on borrowing, server-owned ids, proper HTTP status codes.
- Two unit tests (`BookServiceTest`) and an H2 test profile.

Known gaps this roadmap closes:

| Gap | Consequence | Phase |
|---|---|---|
| No schema migrations (`ddl-auto: update`) | Schema changes are uncontrolled | 1 |
| No Dockerfiles, no CI | The app cannot be started or verified in one command | 1 |
| H2 used for tests | Hides PostgreSQL behaviour (locks, partial indexes) | 1 |
| Almost no tests | Regressions go unnoticed | 1 and every phase |
| `Book` mixes title and physical copy | Cannot represent two owners of the same title | 2 |
| Loan = two booleans, no dates | No lifecycle, no meeting, no late returns | 3 |
| Feedback rates a book, any user, any number of times | Cannot build a reputation | 4 |
| No docs, no ADRs | Hard to review and to defend | 0 and every phase |

---

## 4. Roadmap at a glance

| Phase | Goal | Visible result | Est. | Release |
|---|---|---|---|---|
| 0 | Project set-up | Branches, issues, `docs/`, ADR template | 1 | – |
| 1 | Engineering foundation | `docker compose up --build` runs everything; CI is green | 5 | v1.1.0 |
| 2 | `Book` / `BookCopy` | Several members own the same title | 7 | v2.0.0-alpha.1 |
| 3 | Exchanges | Request, accept, hand over, return, with history | 9 | v2.0.0-alpha.2 |
| 4 | Trust and community | Trust score, history, stats, leaderboard, wishlist | 8 | v2.0.0-beta.1 |
| 5 | Security review | JWT understood; documented Keycloak decision | 4 | – |
| 6 | Events and notifications | Notifications on real domain events | 6 | v2.0.0-beta.2 |
| 7 | Observability and deployment | Live demo, Grafana dashboard | 5 | v2.0.0-rc.1 |
| 8 | Portfolio finish | README, diagrams, screenshots, demo video | 3 | v2.0.0 |

Total: about 48 working days, roughly **10 to 12 weeks** at 5 days a week. Phase 5 and parts of 6 and 7 are the first to shrink if time is short (see section 9).

---

## 5. Working agreement

### 5.1 Git workflow

- `main`: stable, tagged releases only. `dev`: integration. One short-lived branch per slice: `feature/<phase>-<slice>` (for example `feature/p2-book-copy-model`).
- Pull request from the slice branch into `dev`, even when working alone. The PR description lists the acceptance criteria and links the issue and the ADR.
- Commit messages follow Conventional Commits (`feat(book):`, `fix(exchange):`, `test(exchange):`, `docs(adr):`, `chore(ci):`).
- One GitHub issue per slice, one milestone per phase, labels `phase-N`.
- Merge `dev` into `main` at the end of a phase, then tag it.

### 5.2 Slice analysis checklist (copy it into each issue)

1. What exists today? (entities, endpoints, pages involved)
2. What do we want to change, in business terms?
3. Why? What problem does it solve for a member?
4. Backend impact (domain, services, security, errors).
5. API impact (new, changed or removed endpoints; OpenAPI regeneration).
6. Angular impact (pages, routes, menu, states: loading, error, empty).
7. Database impact (tables, constraints, indexes).
8. Migration needed? (Flyway script, data conversion, rollback plan.)
9. Tests needed? (unit, integration, API/security; which business rules.)
10. Regression risks, and how they are covered.

### 5.3 Definition of Done (every slice)

- [ ] Acceptance criteria of the slice are met and demonstrable.
- [ ] Business rules covered by unit tests; endpoints and migrations covered by integration tests.
- [ ] CI is green (from Phase 1 onwards).
- [ ] Flyway migration included when the schema changes; `ddl-auto` stays on `validate`.
- [ ] OpenAPI spec and generated Angular client regenerated and committed.
- [ ] Angular screens handle loading, error and empty states.
- [ ] ADR written or updated if a design decision was made.
- [ ] README or `docs/` updated; issue closed with a link to the PR.

### 5.4 Testing strategy

| Level | Tool | What it covers |
|---|---|---|
| Unit | JUnit 5, Mockito | Business rules, state transitions, score formula |
| Integration | Spring Boot Test + Testcontainers (PostgreSQL) | Repositories, Flyway migrations, constraints, locks, security |
| API | MockMvc or `@SpringBootTest` + REST-assured | Status codes, authorization (who may do what) |
| Front end | Angular tests for services and critical components | Main user flows |

Why Testcontainers rather than H2 for integration: H2 differs from PostgreSQL on exactly what Folio relies on (partial unique indexes, row locks, SQL dialect). A passing H2 test proves little about production behaviour (see ADR-0007).

---

## 6. Phase 0 – Project set-up (1 day)

**Goal**: a clean frame in which to work.

- Create `docs/`, `docs/adr/` with the template and the first three ADRs (provided).
- Convert the existing issue board into milestones `Phase 1` … `Phase 8` and add the slices below as issues with the checklist of section 5.2.
- Add a pull-request template containing the Definition of Done.
- Skeleton of the root `README` (what it is, how to run, link to roadmap). It is completed in Phase 8.

**Acceptance**: roadmap and ADR index are on `dev`; every slice of Phase 1 is an issue.

---

## 7. Phase 1 – Engineering foundation (5 days, release v1.1.0)

**Why first**: everything after this phase depends on being able to run, migrate and verify the project reliably. It is also low-risk: it does not change business behaviour.

### 1.1 Flyway migrations (1 day) – ADR-0004
- **Need**: schema evolution must be controlled and reproducible; Phase 2 will be a real data migration.
- **Steps**:
  1. Dump the current schema from a database created by Folio 1.0: `pg_dump --schema-only --no-owner --no-privileges`.
  2. Clean it into `src/main/resources/db/migration/V1__baseline.sql`.
  3. Add `flyway-core` and `flyway-database-postgresql`.
  4. Set `spring.jpa.hibernate.ddl-auto=validate`.
  5. For existing local databases: `spring.flyway.baseline-on-migrate=true` with `baseline-version=1`, so the baseline is skipped there but runs on fresh databases.
- **Acceptance**: a fresh database is created by Flyway alone; the application starts with `validate`.
- **Tests**: an integration test boots the app against an empty PostgreSQL container.
- **Commits**: `build(db): add Flyway`, `feat(db): add baseline migration V1`, `chore(db): validate schema instead of updating it`.

### 1.2 Integration test infrastructure (1 day) – ADR-0007
- Add `spring-boot-testcontainers` and the Testcontainers PostgreSQL module; use `@ServiceConnection`.
- A shared abstract test base with one container for the whole suite.
- Port the existing `contextLoads` test; keep H2 only for pure unit tests that need no database, or remove it.
- **Acceptance**: `./mvnw verify` runs unit and integration tests; a locking test proves that two concurrent borrows of the same book leave exactly one successful loan.

### 1.3 Containers (1.5 days) – ADR-0005
- Backend `Dockerfile`, multi-stage: Maven build, then a slim Java 21 JRE image; run as a non-root user.
- Frontend `Dockerfile`, multi-stage: Node build, then nginx serving the SPA (with fallback to `index.html`). Use the Node version your Angular CLI requires (check `ng version`).
- `docker-compose.yml`: `db`, `maildev`, `backend`, `frontend`, with health checks and `depends_on` conditions.
- Configuration through environment variables; provide `.env.example`; `JWT_SECRET` is mandatory and never committed.
- Uploads: a named volume mounted on the uploads directory (object storage is deferred until a deployment target requires it, see ADR-0005).
- **Acceptance**: from a clean clone, `cp .env.example .env && docker compose up --build` gives a working application.

### 1.4 Continuous integration (1 day) – ADR-0006
- GitHub Actions workflow on every push and pull request:
  - backend job: Java 21, Maven cache, `./mvnw verify` (Testcontainers works on the hosted runners);
  - frontend job: `npm ci`, lint, tests, production build.
- Add the status badge to the README; require the checks on `dev` and `main`.
- **Why GitHub Actions rather than Jenkins**: no server to maintain, workflow versioned with the code, native PR integration (see ADR-0006).

### 1.5 Health and housekeeping (0.5 day)
- Actuator with only `health` and `info` exposed; liveness and readiness probes.
- Rename the French package `commun` to `common`; remove dead code left from the tutorial.
- **Release**: merge to `main`, tag `v1.1.0`, write release notes.

---

## 8. Phase 2 – `Book` / `BookCopy` (7 days, release v2.0.0-alpha.1)

**Business need**: several members can own the same title, and each physical copy has one owner and at most one holder at a time.

### 2.0 Analysis and ADR-0008 (1 day, no code)
Write the analysis before touching the code:

- **Target model**
  - `Book` (catalog): `id`, `title`, `author`, `isbn`, `description`, `cover`.
  - `BookCopy`: `id`, `book`, `owner`, `condition`, `shareable`, `archived`.
- **Migration strategy** (the heart of this phase):
  1. The existing `book` table is really a table of copies. Create the new catalog table and a `book_copy` table.
  2. Fill the catalog with distinct titles. Group by ISBN when present, otherwise by normalised title and author (lower case, trimmed). Document the rule and its limits (typos create duplicates).
  3. Create one `book_copy` per existing row, pointing at its catalog entry, and keep owner, shareable, archived.
  4. Re-point `feedback` and the loan history to the copy.
  5. Drop obsolete columns in a *later* migration, once the application runs on the new model.
- **API compatibility**: decide whether to keep the old endpoints temporarily or replace them; regenerate the client.
- **Alternatives considered**: keep a single table with a `parent_book_id`; reject because it mixes two concepts.

### 2.1 Database migration (1.5 days)
- `V2__book_catalog_and_copies.sql` as designed above.
- **Tests**: an integration test applies V1, inserts sample data (including two owners of the same title), applies V2, and checks counts and relations.
- **Acceptance**: the migration is idempotent on a fresh database and correct on a database containing Folio 1.0 data.

### 2.2 Domain, services and API (2.5 days)
- Entities, repositories, mappers, services.
- Catalog endpoints (search titles, availability counts) and owner endpoints (manage my copies).
- Business rules with unit tests: only the owner manages a copy; a copy that is archived or not shareable cannot be requested; adding a copy to an existing title reuses the catalog entry.
- Move cover handling to the catalog or to the copy (decide and record it).

### 2.3 Angular (2 days)
- Discover page: catalog cards with "N copies, M available".
- My Books: manage copies.
- Handle loading, error and empty states on every page touched.

### 2.4 Close the phase
- Update the ERD in `docs/`; merge `dev` to `main`; tag `v2.0.0-alpha.1`.

---

## 9. Phase 3 – Exchanges (9 days, release v2.0.0-alpha.2)

**Business need**: model a real exchange between two members: request, agreement, meeting, hand-over, return.

### 3.0 Analysis and ADR-0009, ADR-0010, ADR-0011 (1 day)

**Lifecycle**: the long list in the original brief is simplified, because some steps are data rather than states.

```
PENDING --accept--> ACCEPTED --confirm hand-over--> ACTIVE --confirm return--> RETURNED
   |                    |
   +--reject--> REJECTED   +--cancel--> CANCELLED
   +--expire--> EXPIRED
```

| Decision | Reasoning |
|---|---|
| `HANDED_OVER` and `BORROWED` are one state, `ACTIVE` | They describe the same moment |
| `MEETING_SCHEDULED` is not a state | Meeting place and time are attributes of the request |
| `OVERDUE` is derived (`dueDate < now` while `ACTIVE`) | Storing it would need a job and can become inconsistent |
| `RETURNED` is final | `COMPLETED` only makes sense if something follows the return; reviews can be attached to `RETURNED` |
| The owner confirms hand-over and return | Prevents "I gave it back" disputes (double confirmation) |

**Invariant**: a copy has **at most one active exchange** (`ACCEPTED` or `ACTIVE`). It is enforced by the database, not only by an `if`:

```sql
CREATE UNIQUE INDEX ux_exchange_one_active_per_copy
  ON exchange_request (copy_id) WHERE status IN ('ACCEPTED', 'ACTIVE');
```

Keep the pessimistic lock on the copy as a second protection, and explain the pair in the ADR.

**Privacy of meetings**: store only `city` and `area` on the member profile; the meeting place is free text agreed in the exchange. No home address is ever stored.

### 3.1 Data model and migration (1.5 days)
- Tables: `exchange_request` with `requested_at`, `accepted_at`, `handed_over_at`, `due_date`, `returned_at`, `meeting_place`, `status`, and links to copy, requester and owner.
- Migrate the 1.0 loan history into exchanges (`returned` and `returnApproved` map to `ACTIVE` or `RETURNED`), then retire `BookTransactionHistory`.
- **Tests**: migration test with sample history; constraint test proving that two active exchanges on one copy are impossible.

### 3.2 State machine in the domain (2 days)
- Transitions live in the domain object (not in controllers), each returning an explicit error for forbidden moves.
- **Unit tests**: a full transition matrix (every state × every action), plus ownership rules (only the owner accepts, hand-over and return are confirmed by the owner, only the requester cancels a pending request).
- **Concurrency test**: two simultaneous accepts on two requests for the same copy: exactly one succeeds.

### 3.3 API (1.5 days)
- Endpoints: create request, accept, reject, cancel, confirm hand-over, confirm return, list incoming, list outgoing, history.
- Scheduled job to expire stale `PENDING` requests (ADR: scheduled job now, event-driven later).
- **API/security tests** for authorization on every endpoint.

### 3.4 Angular (2 days)
- Menu reorganised: Home, Discover, My Library (My Books, Borrowed, Wishlist), Exchanges (Incoming, Outgoing, History), Profile.
- Pages: request a copy (with meeting proposal), incoming and outgoing lists with the right action buttons per state, history.

### 3.5 Close the phase
- Update the lifecycle diagram (Mermaid) in `docs/`; tag `v2.0.0-alpha.2`.

---

## 10. Phase 4 – Trust and community (8 days, release v2.0.0-beta.1)

**Business need**: "Why lend my book to someone I do not know?" Reputation must be **explainable** and fed by real exchanges.

### 4.0 Analysis and ADR-0012 (1 day)
- Replace the book `Feedback` with a **review of the other member**, attached to a `RETURNED` exchange: one review per participant per exchange, rating 1–5 and a comment.
- **Trust score** (initial proposal, to be tuned and documented):
  - Components: on-time returns, average rating, share of accepted exchanges that were completed, volume of completed exchanges.
  - Each rate is **smoothed** for small samples: `smoothed = (successes + m × prior) / (n + m)`, with `m = 3` and `prior = 0.7`, so one good exchange does not give 100/100.
  - `score = 100 × (0.35 × onTime + 0.30 × rating + 0.20 × completion + 0.15 × min(1, completed / 20))`, minus penalties: no-show −5 each, late cancellation −3 each, total penalty capped at −30.
  - Show **"New member"** until 3 completed exchanges.
  - Borrower behaviour and lender behaviour are tracked separately (returning on time is not the same skill as answering requests).
- Alternatives: simple average of ratings (easy to manipulate, ignores sample size); undocumented weights (not defensible). The ADR must include a table of worked examples.

### 4.1 Reviews and score (3 days)
- Domain service computing the score; recomputed when an exchange reaches `RETURNED` and stored as a snapshot on the profile.
- **Unit tests**: a table of cases (new member, perfect record, one late return, no-show penalty, cap).

### 4.2 History and statistics (1.5 days)
- "My exchange history" and counters: books shared, borrowed, successful exchanges, on-time rate, average rating, trust score.

### 4.3 Community: leaderboard and badges (1.5 days)
- Monthly leaderboard on completed exchanges (tie-break on trust score).
- Badges with real rules, computed from data: First Exchange (1 completed), Book Contributor (5 shareable copies), Trusted Member (score ≥ 80 and ≥ 10 completed), Community Champion (top 3 of the month).

### 4.4 Wishlist (1 day)
- Wishlist of catalog titles with "N members own it, M available" and a link to the available copies. Registering for a waiting list is stored here; the notification comes in Phase 6.

### 4.5 Home as a dashboard (0.5 day)
- Welcome, own score and counters, recently available books, top members. Keep it light: only what has data behind it.
- **Close**: tag `v2.0.0-beta.1`.

---

## 11. Phase 5 – Security review (4 days)

**Goal**: understand the current implementation well enough to defend it, then take a documented decision about Keycloak.

### 5.1 Understand and harden the homemade JWT (2 days)
- Map the whole chain (login, token creation, filter, authorities, expiry) in a short doc with a sequence diagram.
- Review: token lifetime, refresh-token policy, password rules, rate limiting on login and on activation codes (6-digit code, no attempt limit today), CORS configuration from properties, secrets handling.
- **Tests**: security tests for 401 and 403 on every protected endpoint.

### 5.2 Keycloak decision (2 days, time-boxed) – ADR-0013
- **What Keycloak would take over**: registration, email activation, password reset, optional social login and MFA, standard OIDC tokens validated by a Spring resource server.
- **What it costs**: one more service to run, realm configuration, Angular OIDC integration, user migration.
- Spike on branch `feature/p5-keycloak-integration` (maximum one day). Decide with explicit criteria (maintenance saved, security gained, complexity added).
- Either outcome is a good result if the ADR is honest: "adopted because…" or "not adopted because the cost is not justified at this size, and here is when it would be".

---

## 12. Phase 6 – Events and notifications (6 days, release v2.0.0-beta.2)

**Business need**: members must learn that something happened (request received, accepted, return due, a wanted copy is available) without refreshing the app.

### 6.1 Domain events in the monolith (2 days) – ADR-0014
- Events: `ExchangeRequested`, `ExchangeAccepted`, `BookHandedOver`, `BookReturned`, `ReturnOverdue`, `CopyAvailable`.
- Publish with Spring application events; store them with a **transactional outbox** table so that an event is never lost or sent for a rolled-back transaction.
- **Tests**: an exchange transition produces exactly one outbox event.

### 6.2 Notifications (2 days)
- In-app notifications and emails (MailDev locally) triggered by events.
- Waiting list: when `BookReturned` frees a copy, notify the next interested member.
- Consumers are idempotent (a replayed event does not send twice).

### 6.3 Kafka: decide with evidence (2 days) – ADR-0014
- **Honest assessment**: for a single application, in-process events plus an outbox are enough in production. Kafka becomes justified when notifications or statistics run as separate consumers that must scale or fail independently.
- Options: (a) stay with outbox and in-process consumers; (b) publish the outbox to Kafka and run a separate notification consumer (Testcontainers Kafka for tests).
- Take (b) only if you can explain the trade-off in the ADR; "learning goal" is a legitimate reason as long as it is stated as such.

---

## 13. Phase 7 – Observability and deployment (5 days, release v2.0.0-rc.1)

### 7.1 Metrics (2 days) – ADR-0015
- Micrometer and Actuator exposing Prometheus metrics (endpoint restricted), Prometheus and Grafana in a separate compose profile.
- Dashboard: request rate, latency percentiles, error rate, JVM memory, database pool, plus business counters (exchanges per state).
- Structured logs with a correlation id per request.

### 7.2 Live deployment (2 days) – ADR-0016
- Choose a host after checking current free tiers and credits; keep a free fallback. Requirements: PostgreSQL, a persistent volume or object storage for covers, an SMTP service for activation emails.
- Seed data and a demo account documented in the README; no real personal data.
- Smoke test after deployment (health endpoint and one business flow).

### 7.3 Kubernetes (optional, 1 day) – ADR-0017
- Only if everything above is done. Manifests for Deployment, Service, ConfigMap, Secret and Ingress on a local cluster, with probes on the actuator health groups. The goal is to explain each manifest, not to copy them.

---

## 14. Phase 8 – Portfolio finish (3 days, release v2.0.0)

- **README**: problem, features, screenshots, architecture (backend, frontend), data model, security, events, testing, CI/CD, observability, how to run, and **Design Decisions / Why?** linking each ADR.
- **Diagrams** (Mermaid, versioned in the repo): context, components, ERD, exchange lifecycle, one sequence diagram for borrowing.
- Short demo video and the live link.
- Measure and record real numbers: tests, coverage on the service layer, endpoints, migrations.
- Update the portfolio, CV and LinkedIn from these measured numbers only.

---

## 15. Suggested calendar (12 weeks)

| Week | Content |
|---|---|
| 1 | Phase 0 and Phase 1 (1.1–1.5) |
| 2–3 | Phase 2 |
| 3–5 | Phase 3 |
| 6–7 | Phase 4 |
| 8 | Phase 5 |
| 9–10 | Phase 6 |
| 11 | Phase 7 |
| 12 | Phase 8, buffer |

Weekly ritual (30 minutes, Friday): what is done, what slipped and why, adjust the next week, update the issue board.

---

## 16. Risks and what to cut

| Risk | Mitigation |
|---|---|
| The `Book` migration corrupts data | Migration tests on realistic sample data; keep a database backup before running |
| Scope creep | Anything not in a slice goes to an issue labelled `idea`, not into the current branch |
| Estimates too optimistic | Re-estimate after Phase 1; cut according to the order below |
| Burn-out | Plan 4–5 focused hours per day and keep time for job applications and rest |

**If time runs short, cut in this order**: Kubernetes, Kafka (keep outbox and in-process events), badges and leaderboard, Keycloak (keep the security review and the ADR), Grafana. **Never cut**: Flyway, Docker, CI, `BookCopy`, exchanges with the state machine, tests, ADRs and the README.

---

## 17. What each milestone lets you show

| Release | What it proves |
|---|---|
| v1.1.0 | You run, migrate and verify a project professionally (migrations, containers, CI) |
| v2.0.0-alpha.1 | You can redesign a data model and migrate real data safely |
| v2.0.0-alpha.2 | You model a business process as a tested state machine with database invariants |
| v2.0.0-beta.1 | You design an explainable scoring rule and defend its choices |
| v2.0.0-beta.2 | You use events where they bring something, and you weigh Kafka honestly |
| v2.0.0 | A documented, observable, deployed application whose decisions you can explain |
