# Account and browser safety

Apply these safeguards when working with authenticated services, browser automation, or multiple accounts.

## Default mode

- Read-only collection and diagnosis first.
- One browser context or isolated worker per account.
- Never place passwords, cookies, refresh tokens, or payment data in prompts, logs, screenshots, or repository files.
- Keep credentials in the approved local secret mechanism and pass only short-lived scoped access to the worker.
- Record account identity, timestamp, page or API source, data freshness, and evidence hash for every conclusion.
- Stop when login expires, page structure changes, identity is uncertain, or data sources disagree.

## Side-effect approval

Require fresh human approval immediately before changing permissions, sending messages, committing funds, deleting records, or making other high-risk external changes. Show the target account, current value, proposed value, reason, evidence, expected effect, and rollback or recovery path.

## Platform change handling

Treat selectors, page layouts, permission screens, service policies, and data definitions as volatile. A failed locator or unexpected page must create a compatibility issue with a snapshot and last-known version. Do not guess a new selector or silently continue with a different account.

## Data integrity

Use idempotency keys for actions, account-scoped identifiers, timestamps with time zones, source labels, and explicit missing or delayed states. Never merge data across accounts without an account key and a test that proves isolation.

## Shadow mode

Before enabling any write action, run the full workflow in an authorized read-only environment. Compare the diagnosis with human review and keep the system in shadow mode until critical false positives, false negatives, and account mix-ups are resolved.
