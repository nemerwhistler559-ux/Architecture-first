# Agent Architecture Guide

Use this reference when designing Agent systems, Codex skills, or multi-agent workflows.

## 1. Avoid one giant prompt

Do not put orchestration, tool docs, business policy, memory rules, UI copy, and domain examples into one massive prompt. Split by responsibility:

- Orchestrator: decides what should happen next.
- Specialist agents/skills: know how to do one job well.
- Tools/scripts: perform deterministic actions.
- Memory/state: explicit storage, not hidden prompt assumptions.
- Evals: catch regressions in agent behavior.

## 2. Skill design

A good skill should have:

- Clear trigger description in frontmatter.
- Short procedural body.
- References for detailed checklists or domain docs.
- Scripts for repeated deterministic operations.
- No unrelated README/changelog clutter.

Write skills as instructions to a future agent, not as a blog post.

## 3. Multi-agent decomposition

Use multiple agents only when parallelism or independence helps:

- Frontend vs backend implementation.
- Security review vs feature implementation.
- Test-writing vs code-writing.
- Competitive research vs product implementation.

Do not create agents just to simulate progress. Always define handoff artifacts: files changed, tests run, assumptions, remaining risks.

## 4. Tool boundaries

Agent tools should be narrow and typed:

- One tool per deterministic operation.
- Avoid tools that accept vague free-form commands unless necessary.
- Validate inputs at tool boundary.
- Return structured outputs that downstream agents can use.
- Catch expected failures at the tool boundary and return readable, user-facing errors instead of raw tracebacks.
- Keep tool names aligned with CLI/dashboard/workflow names, or document why they differ.
- Add import/smoke tests for each Agent server and important tool wrapper.

## 5. Human gates and workflow stops

For Agent workflows with review or publishing risk:

- Make the stop point explicit in code and docs.
- Persist enough state for a human to resume after restart.
- Require human confirmation before drafting, rendering, publishing, sending email, charging money, or destructive changes.
- Remove or disable obsolete downstream actions from every surface, not only from the core workflow.
- When the Agent stops before publishing, do not leave hidden automation that can still publish or send.

## 6. User-facing fallback quality

If the Agent produces user-facing summaries, titles, reports, or briefs without an LLM:

- Prefer conservative, readable output over literal templates.
- Avoid leaking untranslated or noisy source text when the product promise says the output is localized or summarized.
- Add regression tests using realistic examples, not only import tests.
- If a fallback is intentionally low quality, label it as fallback output in the UI or report.

## 7. Agent production readiness

Before considering an Agent workflow production-ready:

- Add eval cases for common and dangerous tasks.
- Add logging/tracing for decisions and tool calls.
- Add permission gates for destructive actions.
- Separate dev/test/prod credentials and modes.
- Store important state outside prompt context.
- Document escalation paths when the agent is uncertain.
- Verify all operator surfaces agree: MCP tools, CLI commands, dashboard actions, CI jobs, docs, and env examples.
- Run full relevant checks plus Agent entrypoint smoke tests before calling it ready.
