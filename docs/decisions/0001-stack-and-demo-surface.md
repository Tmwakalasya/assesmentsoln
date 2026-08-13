# ADR 0001: Python stack and local legacy proxy

- Status: Accepted
- Date: 2026-08-13

## Context

The assignment requires one real LLM-driven UI discovery, deterministic replay, controlled error
states, human takeover of the same session, and a credible path beyond clean browser DOMs. The
implementation must remain small enough to understand and defend end to end.

## Decision

- Support Python 3.12 through 3.14 and use `uv` for reproducible environments. The supported range
  is deliberately bounded to versions exercised locally or in CI.
- Use Playwright as the first surface adapter, with screenshots and accessibility information
  available during discovery rather than relying on test IDs.
- Use the OpenAI Responses API behind a provider-neutral model boundary. The live model is
  configured by environment variable; `gpt-5.6-terra` is the initial default.
- Build a local, intentionally legacy-style member-service proxy as the target. It will expose
  controlled business outcomes and failures without real credentials, PII, public-site terms, or
  external availability affecting the demonstration.

## Consequences

The project can demonstrate the difficult runtime states repeatedly and safely. A local proxy is
less representative than an actual vendor application, so its markup will intentionally avoid
test IDs and include legacy structures. Desktop execution and real tenant variation remain design
extensions rather than implementation scope.
