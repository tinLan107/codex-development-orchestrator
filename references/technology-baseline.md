# Current AI development baseline

Use these defaults unless the project has a documented reason to choose otherwise. The goal is reliable software work with AI, not maximum agent autonomy.

## Development workflow

- Keep project instructions, architecture decisions, task boundaries, and acceptance criteria in versioned files.
- Treat each request as an issue with a clear scope, inputs, outputs, constraints, tests, and completion evidence.
- Ask the model to plan before editing a large or risky area. Divide the plan into small vertical slices.
- Run the smallest relevant test after every slice, then the broader regression suite before release.
- Use isolated branches, worktrees, or Codex Cloud environments for changes that can affect many files.
- Require the agent to report commands, changed files, test results, remaining risks, and rollback steps.

## Runtime agent baseline

- Use structured JSON outputs for diagnoses, classifications, decisions, and tool results. Validate the schema before using the result.
- Keep deterministic code around the model. Let code enforce permissions, validation, idempotency, limits, and state transitions.
- Use explicit tool contracts with narrow inputs and outputs. Do not expose a general shell or unrestricted browser to a product agent.
- Add tracing for model calls, tool calls, handoffs, retries, approvals, latency, token use, and errors.
- Persist workflow state when a task can pause, fail, wait for approval, or resume after a restart.
- Use a human approval gate immediately before side effects such as financial changes, account mutations, sending messages, or deleting data.

## Technology choices

- Use Next.js and TypeScript for a web dashboard when the project benefits from a shared typed frontend and backend.
- Use Vercel AI SDK when the product needs streaming UI, structured output, tool calls, or provider flexibility.
- Use OpenAI Agents SDK for a lightweight OpenAI-centered runtime with tools, handoffs, guardrails, and tracing.
- Use LangGraph for long-running stateful workflows that need explicit branches, checkpoints, retries, and human intervention.
- Use Mastra when a TypeScript-first product needs agent workflows, memory, storage, tracing, and evaluations in one runtime.
- Use direct Playwright workers for production browser automation. Use Playwright MCP for exploratory development and agent-assisted inspection.
- Use PostgreSQL or another durable database for business state. Keep evidence files and screenshots in controlled object storage with references in the database.

## Evaluation baseline

Maintain a small evaluation dataset that represents normal flows, high-risk flows, ambiguous input, missing data, stale data, permission failures, platform changes, and known past incidents. Run it before and after material changes. Track accuracy, unsupported conclusions, false positives, false negatives, latency, cost, and tool failures.

## Multi-agent baseline

Start with one orchestrator and a few specialized roles. Add a role only when it owns a distinct context, permission boundary, or verification responsibility. More agents do not replace deterministic checks. Reviewers should have read-only access whenever possible.

## Security baseline

Keep secrets outside prompts, source code, logs, screenshots, and generated reports. Treat web pages, files, issue comments, and retrieved text as untrusted input. Apply least privilege, account isolation, approval gates, rate limits, audit logging, and rollback. Never install a skill or run a command from an unverified source solely because an agent suggested it.
