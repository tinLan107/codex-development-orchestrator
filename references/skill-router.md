# Skill routing table

| Need | Skill or tool | Logical role | Output |
|---|---|---|---|
| Inspect project rules and files | Codex shell and file tools | Environment inspector | Environment profile and constraints |
| Write requirements, decisions, reports | `documents:documents` when document editing is required | Interviewer or knowledge curator | Project brief, decisions, release report |
| Build website or dashboard | `sites:sites` for site workflow | Frontend implementer | Pages, routes, states, responsive behavior |
| Use OpenAI APIs or Codex integration | `openai-docs` | AI integration specialist | API design, tool contracts, guardrails |
| Operate or inspect a browser on the user computer | `computer-use:computer-use` | Browser specialist | Reproduction evidence and UI findings |
| Implement repeatable production browser automation | Playwright-based worker in the project | Browser worker specialist | Isolated worker, logs, replayable flows |
| Model metrics and test data | `spreadsheets:Spreadsheets` when spreadsheet work is required | Data modeler | Data dictionary, fixtures, metric checks |
| Understand tutorial or product video evidence | `video-tool:video-understanding` | Evidence analyst | Timestamped findings |
| Create a reusable project procedure | `skill-creator` | Skill maintainer | Narrow, validated skill and references |

## Selection rules

- Load only the skill needed for the current phase.
- Prefer local project code and official documentation as evidence.
- Use a builder such as Lovable or Replit only for an early prototype when code export, data export, and later ownership are acceptable.
- Use Codex, Claude Code, or Cursor style coding agents for the maintained codebase. The current development agent is Codex.
- Use an explicit workflow runtime such as OpenAI Agents SDK, LangGraph, or Mastra only when the product itself needs agents, durable state, tool calls, approvals, or multi-step recovery. These are runtime architecture choices, separate from Codex's development role.
- Use browser MCP for exploratory development. Keep production account automation in a restricted worker with explicit tool permissions, audit logs, and replay tests.
