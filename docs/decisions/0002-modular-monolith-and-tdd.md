# ADR 0002: Modular monolith delivered through contract-first TDD

- Status: Accepted
- Date: 2026-08-13

## Context

The assessment rewards coherent boundaries and a complete vertical slice, not distributed
infrastructure. The implementation also needs to remain understandable to its author and easy for
reviewers to verify in small increments.

## Decision

- Build one deployable Python process with modules separated by domain boundaries.
- Define typed contracts before adapters and orchestration depend on them.
- Develop each behavior red-green-refactor: add a focused failing test, implement the smallest
  behavior that passes, then improve structure without changing behavior.
- Keep pull requests narrow, green, and independently reviewable. Introduce dependencies only in
  the slice that consumes them.
- Keep live model calls out of the default test suite. Test the model boundary with deterministic
  fakes, then preserve the required genuine run as redacted evidence.

## Consequences

Most behavior can be tested quickly without browsers or network access, while explicit adapter
contracts preserve the real end-to-end path. Some cross-module refactoring may require follow-up
PRs, but that cost is preferable to an unreviewable initial implementation.
