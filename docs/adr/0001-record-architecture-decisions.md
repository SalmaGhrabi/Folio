# ADR-0001: Record architecture decisions

- **Status**: Accepted
- **Date**: 2026-12-29
- **Related**: [ROADMAP](../ROADMAP.md)

## Context

Folio started from a public tutorial and is being turned into a project whose design I can defend. Many technical choices are made along the way (database migrations, test strategy, domain model, security, events). Without a written trace, the reasons are forgotten, and a reviewer sees code but not the thinking behind it.

## Options considered

### Option A: Architecture Decision Records in the repository
- One short Markdown file per decision, numbered, versioned with the code.
- Easy to review in pull requests; history shows how thinking evolved.
- Costs a few minutes per decision.

### Option B: A wiki or an external document
- Easy to edit.
- Drifts away from the code and is not versioned with it.

### Option C: No written decisions
- No cost now, but the reasons are lost and cannot be explained later.

## Decision

Use **ADRs in `docs/adr/`**, based on `0000-template.md`. A decision gets an ADR when it is hard to reverse, when alternatives were seriously compared, or when someone could reasonably ask "why this way?".

## Consequences

- **Positive**: decisions are explainable and reviewable; the README's "Design Decisions" section can link to them.
- **Negative**: a small writing overhead on each significant choice.
- **Follow-ups**: keep the index in `docs/adr/README.md` up to date; link the ADR from the pull request that implements it.
- **When to revisit**: if ADRs become a formality rather than a thinking tool.

## Verification

Each phase of the roadmap ends with its ADRs written and linked from the README.
