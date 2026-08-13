# Incremental delivery roadmap

Every pull request must introduce one coherent boundary or behavior, keep the quality gate green,
and update the report or an architectural decision record when its implementation changes a
design claim.

## Pull request sequence

1. **Project foundation** — packaging, test/lint/type-check gates, CI, living report, and decision
   records. Acceptance: a fresh environment can run every documented quality command.
2. **Capability artifact contract** — versioned metadata, typed parameters and outputs, action and
   target unions, checkpoints, and parameter references. Acceptance: serialization round trips and
   invalid-contract tests define the central public contract before runtime code exists.
3. **Run and result contracts** — run state, success, business outcomes, recoverable conditions,
   hard failures, intervention requests, and control ownership. Acceptance: exhaustive tests make
   invalid state and result combinations unrepresentable.
4. **Legacy proxy surface** — a local member-service application with search, detail, review, and
   controllable not-found, validation, permission, transient load, unexpected-dialog, and session
   expiry states. Acceptance: browser tests prove every intended scenario without an LLM.
5. **Deny-by-default policy gate** — define target and action allowlists and require every action
   to pass policy before a surface adapter can receive it. Acceptance: unit tests prove unknown
   domains, routes, and action types are blocked and allowed operations are passed unchanged.
6. **Browser surface boundary** — define the surface port and implement Playwright session,
   observation, target-resolution, and action primitives. Acceptance: adapter contract tests run
   against the proxy while domain tests remain browser-free.
7. **Deterministic happy-path replay** — interpret a hand-authored artifact, bind parameters,
   resolve targets, execute ordered actions, extract outputs, and verify a checkpoint. Acceptance:
   replay succeeds without any model client being available and every action crosses the policy
   gate before execution.
8. **Replay outcomes and failures** — add bounded waits and retries, expected business outcomes,
   permission and validation handling, ambiguous-target diagnostics, and structured hard-failure
   details.
   Acceptance: table-driven tests exercise each branch of the assignment's error taxonomy.
9. **Risk and approval policy** — classify reversible and irreversible actions, require an
   intervention for risky operations, and integrate that result into replay. Acceptance: risky
   actions stop before reaching the surface and return an intervention with the blocked action and
   reason; discovery and resume integration arrive with their respective later slices.
10. **Redaction and evidence** — centralize sensitive-value redaction, structured JSONL events,
   screenshots, and traces. Each event records the action and a concise reason. Acceptance:
   secret-bearing fixtures never reach artifacts or persisted evidence, stored screenshots are
   masked, and a failed replay contains step-level diagnostics plus a richer signal.
11. **Discovery state machine** — accept a goal plus target/entry point and add the
   observe-decide-act loop, stopping conditions, model port, policy integration, and deterministic
   fake.
   Acceptance: tests cover completion, max steps, timeout, invalid model action, policy rejection,
   risky-action intervention, and dead-end without network access.
12. **OpenAI discovery adapter** — translate OpenAI computer-use responses into domain actions,
   feed updated screenshots back through the Responses API, and preserve provider metadata only
   in run evidence. Acceptance: adapter tests use recorded responses; one genuine run drives the
   proxy and produces an action history.
13. **Artifact synthesis** — enrich discovered coordinates with target fingerprints, parameterize
   invocation values, and save the versioned artifact only after checkpoint verification.
   Acceptance: a genuine successful discovery writes a schema-valid, redacted artifact that can be
   replayed without a model.
14. **Control-transfer state machine** — define allowed owner transitions and resumable paused-run
   behavior. Acceptance: unit tests reject split ownership, invalid resumes, and session changes.
15. **Same-session operator handoff** — route an intervention with context, expose the existing
   headed browser for manual actions, record sanitized action metadata, signal resume, and return
   control through the state machine. Acceptance: an injected blocked state is resolved by a human
   in the original session and replay completes.
16. **Submission evidence** — run the complete happy path, business-outcome/error replay, and
   handoff scenario; commit the saved artifact, discovery log, replay log, and a masked failure
   screenshot/trace under `/evidence/`. Finish the README with key/configuration setup, exact
   discovery and replay commands, and an offline fake-model mode. Acceptance: those commands
   reproduce the full vertical slice from a fresh checkout.

Stretch goals remain out of scope until all sixteen required slices are complete.
