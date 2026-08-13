# Design Report

This is a living draft. Each implementation slice updates the relevant section with the decision,
evidence, and trade-off demonstrated by working code.

## Architecture

The system will be a Python modular monolith. Its core owns capability contracts, replay,
policies, run state, evidence, and control transfer. OpenAI, Playwright, artifact persistence, and
the demonstration application sit behind explicit boundaries. A single process keeps the
assessment's vertical slice easy to run while preserving seams that could later become services.

## Artifact schema

The capability artifact will be a versioned, typed contract rather than a raw model transcript.
It will declare metadata, typed inputs and outputs, ordered actions, deterministic target
strategies, expected business outcomes, and a verifiable success checkpoint. Concrete invocation
values will be represented as parameter references rather than persisted customer data.

## Determinism & error handling

Replay will interpret the saved artifact without asking an LLM to choose an action. Fixed target
resolution, waits, retry limits, output extraction, and checkpoints will make its behavior
inspectable. The result contract will distinguish success, expected business outcomes,
recoverable conditions, and hard failures with step-level diagnostics.

## Heterogeneity & multi-tenant

Surface perception and action will be accessed through an adapter boundary so artifacts describe
intent without depending on Playwright-specific objects. The first implementation targets a local
legacy-style web application. The same contracts can later support desktop adapters and
vendor-level artifacts. Compatibility metadata will identify the vendor product and supported
version range. Specialization will layer restricted version and tenant locator/configuration
overrides over the reviewed base artifact rather than copy its behavior. Resolver or checkpoint
failures will surface drift instead of silently generating a tenant-specific recording.

## Escalation & handoff

A run will have explicit control ownership. When automation becomes blocked or reaches an
approval boundary, it will pause without destroying its browser session, issue an intervention
containing current context and evidence, allow a human to act in that same session, record the
handoff, and resume only after control is returned. Page-level interaction events and the
Playwright trace will capture the manual actions while the same redaction boundary used for
automation removes entered values from durable evidence.

## Safety

A shared policy engine will check both model-proposed discovery actions and artifact-driven replay
actions. It will enforce target and action allowlists, classify risky operations conservatively,
and redact sensitive values before artifacts or logs are persisted. Model instructions alone are
not treated as a security boundary. The demonstration uses synthetic member data. Screenshot
evidence is allowlisted and masked before persistence; unredacted screenshots remain ephemeral.

## Cuts

The implementation will not build production queues, distributed services, a polished operator
console, real bank integrations, desktop automation, or multi-tenant infrastructure. It will build
thin but real seams for each required capability. The next priorities after the assessment would
be encrypted evidence storage with retention policy, artifact approval and rollback, measured
multi-run stability, and a second surface/tenant variant to validate the abstraction boundaries.
