# ADR-0002: Pessimistic locking when borrowing a book

- **Status**: Accepted (to be complemented by a database constraint, see Follow-ups)
- **Date**: 2026-10-15
- **Related**: Folio v1.0 audit; `BookService.borrowBook`, `BookRepository.findByIdForUpdate`

## Context

In Folio 1.0, `borrowBook` first checked that the book was not already borrowed and then inserted a loan, in two separate steps with no protection between them. Two requests arriving at the same time could both pass the check and both create a loan for the same book. Only one member can physically hold a book, so this is a correctness bug, not a performance detail.

The check-then-insert pattern is a classic race condition: the guarantee has to come from the database or from locking, not from the order of statements in the service.

## Options considered

### Option A: Pessimistic lock on the book row
- `findByIdForUpdate` runs a `SELECT … FOR UPDATE` (`PESSIMISTIC_WRITE`) inside a `@Transactional` method. The second request waits until the first one commits, then sees the new loan and is rejected.
- Simple to reason about; correct whatever the number of application instances.
- Serialises borrow attempts on the same book (acceptable: contention per book is very low).

### Option B: Optimistic locking (`@Version`)
- No lock held; a concurrent update fails at commit and must be retried or reported.
- Best when conflicts are rare and retrying is cheap. Here the conflicting action is an insert of a *new* row, so a version column on the book would only detect the conflict if every borrow also modified the book.

### Option C: Unique constraint in the database
- A partial unique index allowing one open loan per book is the strongest guarantee because it cannot be bypassed by any code path.
- Needs a schema migration, which Folio 1.0 did not have yet (no Flyway).

### Option D: `synchronized` in the service
- Works for one JVM only; breaks as soon as there are two instances. Rejected.

### Option E: Do nothing
- Leaves the double-borrow bug. Rejected.

## Decision

Use **Option A** now: lock the book row with `PESSIMISTIC_WRITE` in a transactional `borrowBook`. It fixes the bug immediately without a schema change. Plan **Option C** for the exchange model as the permanent safety net.

## Consequences

- **Positive**: concurrent borrows of one book cannot both succeed; the behaviour is simple to explain and to test.
- **Negative**: borrow attempts on the same book are serialised; the lock only protects code that goes through `borrowBook` (other writers of the loan table are not covered).
- **Follow-ups**: in the exchange phase, add the partial unique index "one active exchange per copy" (ADR-0010) and keep the lock as a second layer. Other operations that change a book's availability (archive, unshare) can use the same locked read.
- **When to revisit**: if lock contention appears in metrics, or once the database constraint makes the lock redundant.

## Verification

- Unit tests cover the borrowing rules.
- A concurrency integration test (planned in Phase 1) starts several simultaneous borrows of one book and expects exactly one success.
- Manual check: send parallel borrow requests for the same book with different accounts and confirm that exactly one is accepted *(tick this once done)*.
