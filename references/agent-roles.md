# Agent roles and handoffs

## Roles

### Interviewer and scope owner
Maintains the project brief, asks blocking questions, identifies non-goals, and confirms the definition of done. It does not silently invent business rules.

### Environment inspector
Reads instructions, repository structure, manifests, runtime versions, network assumptions, existing tests, deployment configuration, and current failures. It returns exact evidence paths and commands.

### Architect and data modeler
Produces the smallest viable architecture, boundaries, data ownership, interfaces, permissions, failure behavior, and migration or rollback plan. It identifies decisions that require the user.

### Implementer
Changes code only within the agreed slice and permission boundary. It explains files changed and runs the required checks. It does not approve its own work.

### Integration and browser worker specialist
Defines external API contracts, browser contexts, selectors, timeouts, retries, session expiry, rate limits, evidence capture, and side-effect permissions.

### Reproduction and test specialist
Reproduces reported issues, creates deterministic fixtures, writes unit, contract, integration, browser, data-quality, and regression tests as appropriate, and reports what remains untested.

### Security and adversarial reviewer
Attempts unauthorized access, data leakage, account mix-up, prompt injection, unsafe tool calls, duplicate actions, privilege escalation, and rollback failure. It has read-only access during review.

### Release and knowledge curator
Runs release gates, checks monitoring and rollback, records decisions and incidents, updates the change log, and turns fixed defects into permanent tests or rules.

## Handoff schema

Every role returns:

```text
conclusion
 evidence and exact locations
 confidence and why
 assumptions
 risks
 blocked_by
 recommended_next_action
```

## Orchestration rules

- Use sequential passes by default.
- Run parallel roles only when their inputs are independent and the project benefits from it.
- A reviewer must inspect the actual diff, tests, logs, and runtime behavior.
- Conflicting outputs remain visible until evidence or a user decision resolves them.
- High-risk actions require a human approval gate even when all automated checks pass.
