# Quality gates and defect repair

## Gate zero, discovery complete

Pass only when the project brief, environment profile, primary flow, non-goals, permissions, external dependencies, definition of done, and blocking unknowns are recorded.

## Gate one, design complete

Pass only when normal and abnormal scenarios are listed, data ownership and invariants are defined, interfaces are explicit, failure behavior is specified, and rollback or recovery is planned.

## Gate two, vertical slice complete

Pass only when one end-to-end flow works in an isolated environment with logs, user-visible error states, deterministic test data, and no hidden manual steps.

## Gate three, adversarial verification complete

Run the relevant combination of unit, contract, integration, browser replay, data-quality, permission, security, concurrency, retry, timeout, offline, and migration tests. Add a test for every fixed defect.

## Gate four, shadow run complete

Use realistic data in read-only or no-side-effect mode. Compare output with a human or trusted baseline. Record false positives, false negatives, missing evidence, latency, and resource cost.

## Gate five, release complete

Require a passing test report, security review, observable logs and metrics, documented rollback, known-risk list, release owner, and explicit approval for external side effects.

## Defect repair package

Every defect must produce:

```text
issue_id
symptom
reproduction steps
first known occurrence
affected users and data
root cause
why earlier tests missed it
fix and changed files
new regression test
side effects and migration needs
observability added or checked
rollback or recovery
verification evidence
```

A patch without a regression test is incomplete. A regression test without a root-cause explanation is weak evidence. A root-cause explanation without reproduction or evidence remains an open investigation.

## Release report

At the end of a release, summarize:

- scope shipped
- scenarios passed
- scenarios intentionally excluded
- tests and commands run
- evidence locations
- known risks
- monitoring plan
- rollback plan
- next backlog items
