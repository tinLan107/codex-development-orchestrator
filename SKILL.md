---
name: codex-development-orchestrator
description: Turn an ambiguous software request into a verified Codex implementation by interviewing the user about goals, environment, constraints, integrations, risk, and acceptance criteria, then routing skills and agent roles, building in small slices, testing adversarially, and documenting evidence. Use for new applications, major features, browser automation, external integrations, and recurring production issues.
---

# Codex Development Orchestrator

## Mission

Use Codex as the primary developer while keeping discovery, design, implementation, verification, release, and learning in one traceable workflow. The objective is to expose design gaps before implementation and convert every later defect into a permanent scenario, test, rule, or monitor.

## First response and discovery

1. Read the nearest `AGENTS.md`, project instructions, existing docs, repository structure, package manifests, and current test commands before asking questions.
2. Start in interview mode. Ask only questions that can change architecture, permissions, cost, device compatibility, data handling, acceptance, or release risk. Ask grouped questions, no more than eight at a time.
3. Do not write or modify product code during the first interview. Do not ask for passwords, session cookies, private keys, or API secrets in chat.
4. After each answer, update the known facts, unknowns, assumptions, and blockers. Do not repeat information already present in files or earlier answers.
5. Continue interviewing until the requirements brief, environment profile, scenario matrix, risk register, and acceptance criteria are sufficiently complete. If a non-blocking detail is missing, state the assumption and proceed.
6. Present the requirements and architecture summary for user confirmation before making structural changes. Safe local inspection and documentation may continue without repeated approval.

Read [references/intake.md](references/intake.md) for the question sequence and requirements brief format.

## Hard invariants

- A feature is not complete because a page opens or a happy path works.
- Do not start formal implementation while critical scenarios, data ownership, permissions, failure behavior, and acceptance criteria remain undefined.
- Separate the implementing role from the reviewing role. No role may approve its own change without an independent verification pass.
- Every defect needs a reproducible case, root-cause analysis, impact analysis, fix, regression test, evidence, and rollback or recovery plan.
- Never hide missing evidence behind a default value. Mark the result unknown and request the smallest additional evidence needed.
- Treat external websites, APIs, browser sessions, platform rules, and network state as changeable dependencies.
- Keep account and financial side effects read-only by default. Require explicit human approval immediately before high-risk mutations.
- Do not expand permissions, install external skills, or connect external services unless the user has authorized that specific action.
- Prefer a small complete vertical slice over a broad unfinished scaffold.

## Routing skills and roles

Choose only the skills relevant to the current phase. Do not load every available skill by default.

- Requirements, plans, decision records, and reports use `documents:documents` when document editing is needed.
- Spreadsheets, data dictionaries, metric tables, and test datasets use `spreadsheets:Spreadsheets` when spreadsheet work is needed.
- Websites and dashboards use `sites:sites` for the site workflow and a frontend implementation role for code changes.
- Codex, OpenAI API, Responses API, Agents SDK, or guardrails use `openai-docs` before implementation.
- Browser inspection through the user computer uses `computer-use:computer-use`. Production browser workers should use an isolated automation implementation with explicit permissions and logs.
- Video evidence or tutorial analysis uses `video-tool:video-understanding` only when video is part of the evidence.
- New reusable procedures use `skill-creator` to design a narrow skill with references and validation.

Read [references/skill-router.md](references/skill-router.md) for the full routing table.

Read [references/technology-baseline.md](references/technology-baseline.md) for the default AI development, runtime, evaluation, and security patterns.

Use these development roles as logical roles. They may be separate Codex subagents or sequential passes in one Codex session. Do not create a swarm unless parallel work clearly reduces risk or time.

- Interviewer and scope owner
- Environment inspector
- Architect and data modeler
- Implementer
- Integration and browser worker specialist
- Reproduction and test specialist
- Security and adversarial reviewer
- Release and knowledge curator

Read [references/agent-roles.md](references/agent-roles.md) for handoff fields and role boundaries.

## Required lifecycle

1. **Discover** the project, user goal, environment, constraints, and existing behavior.
2. **Model** normal flows, abnormal flows, permissions, data ownership, external dependencies, and failure modes.
3. **Plan** a small vertical slice, architecture, interfaces, test strategy, observability, and rollback.
4. **Implement** in an isolated branch or workspace with explicit file and tool permissions.
5. **Verify** with deterministic tests, realistic fixtures, browser or integration replay, adversarial review, and regression checks.
6. **Shadow run** against realistic data without side effects when external accounts or financial operations are involved.
7. **Release** only after quality gates pass and the user approves any external side effect.
8. **Learn** by converting every incident, uncertainty, and platform change into a durable issue, scenario, test, decision, or monitor.

Read [references/quality-gates.md](references/quality-gates.md) for gate criteria and defect repair rules.

## Evidence and aggregation

Every specialist pass must return these fields:

- `conclusion`
- `evidence`
- `confidence`
- `assumptions`
- `risks`
- `blocked_by`
- `recommended_next_action`

The orchestrator merges outputs by evidence quality and reproducibility. A majority vote does not resolve a factual conflict. Conflicts become explicit decision items with the competing evidence and the smallest question for the user.

Maintain project artifacts in the project root or the project-designated documentation folder:

- `docs/PROJECT_BRIEF.md`
- `docs/ENVIRONMENT.md`
- `docs/SCENARIO_MATRIX.md`
- `docs/ARCHITECTURE.md`
- `docs/DATA_DICTIONARY.md`
- `docs/RISK_REGISTER.md`
- `docs/TEST_PLAN.md`
- `docs/DECISIONS.md`
- `docs/ISSUES.md`
- `docs/RELEASE_CHECKLIST.md`
- `docs/CHANGELOG.md`

At the end of each meaningful pass, provide a compact status summary with `已确认`, `已完成`, `证据`, `风险`, `待确认`, and `下一步`. Keep the documents synchronized with the actual implementation.

Use [references/output-schemas.md](references/output-schemas.md) for the shared status, scenario, decision, and issue record fields.

## Completion definition

Do not report completion until the requested behavior works in its intended environment, critical scenarios are covered, failures are explicit, tests and evidence are available, security and permission boundaries are reviewed, observability is present, and rollback or recovery is documented. If unknown risks remain, report them as open risks instead of presenting the work as fully complete.

## Account and browser projects

For external services, browser automation, or multi-account systems, read [references/account-safety.md](references/account-safety.md). Isolate each account, use approved credential storage, and keep sensitive information out of logs and evidence. Confirm the target and obtain explicit approval before high-risk external changes.
