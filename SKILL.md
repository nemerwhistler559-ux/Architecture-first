---
name: software-architecture-first
description: Architecture-first workflow for building maintainable software products, web apps, desktop apps, backend services, and agent systems. Use when starting a new project, adding major features, splitting a growing codebase, writing an Agent/app architecture, reviewing architecture debt, or when the user warns about avoiding giant files, messy folders, hard-to-maintain structure, test/prod separation, persistence, auth, payments, or scalable frontend/backend boundaries.
---

# Software Architecture First

Use this skill to prevent the common failure mode of rushing into one large file and paying for it later. Start with maintainable boundaries, verify the current codebase before trusting summaries, then implement vertical slices.

## Core rule

Do not begin by building a giant `app.py`, `server.py`, `main.js`, or one monolithic Agent prompt. First create a small architecture map, module boundaries, data ownership, and validation plan. Then code the thinnest working slice.

When reviewing or refactoring an existing project, do not accept a prior summary or user-provided change list as fact. Verify the live workspace with file reads, diffs, imports, and tests before saying what is done.

## Workflow

### 0. Lock scope and evidence

Before auditing or changing an existing project:

- Confirm the intended project root and do not inspect sibling projects unless the user explicitly asks.
- Run a quick evidence pass: `git status`, targeted `git diff`, key config reads, and the smallest relevant smoke command.
- Compare claimed changes with actual files. Say “claimed but not present” when they diverge.
- Separate product decisions from environment noise. For example, a sandbox limitation is not the same as a project failure, but a broken import in the project is.
- Record exactly which checks passed, failed, or were skipped.

### 1. Clarify the product shape quickly

Answer or infer these before coding:

- Product surfaces: web, desktop, mobile, CLI, API, admin, background worker, Agent.
- Core workflows: user journey, admin journey, payment/subscription journey, data import/export journey.
- Runtime modes: test/dev/staging/production and what must differ between them.
- Data that must survive restart: users, memberships, payments, tasks, files, histories, audit logs.
- External providers: auth, email, payment, AI models, storage, video/audio processing.
- Public or operator-facing surfaces that can go stale: CLI commands, dashboards, workflows, MCP tools, Docker/hosting config, docs, examples, compatibility modules.

If anything is unknown, make a safe assumption and document it rather than blocking forever.

### 2. Produce a small architecture proposal before files

For new projects or major refactors, output:

```text
Architecture proposal
- Surfaces:
- Backend modules:
- Frontend modules:
- Data stores:
- Background jobs:
- Integration seams:
- Test strategy:
- First vertical slice:
```

Keep it concrete. Avoid generic textbook architecture.

### 3. Create folders by responsibility, not by accident

Prefer this shape for full-stack apps:

```text
project/
  docs/ or ARCHITECTURE.md
  backend/ or src/
    api/routes/          # HTTP boundary only
    services/            # business use cases
    repositories/        # database access
    integrations/        # external APIs/providers
    workers/             # background jobs
    schemas/ or models/  # request/response/domain types
    core/                # config, paths, errors, security
    db/                  # migrations/session/schema
  frontend/ or src/
    app/                 # boot, state, routing
    api/                 # backend client
    modules/             # feature modules
    ui/                  # shared UI primitives/layout
    styles/              # design system/tokens
  tests/
  scripts/
```

For Agent systems, prefer:

```text
agents/
  orchestrator/          # routing/planning only
  tools/                 # deterministic operations
  skills/ or prompts/    # task-specific instructions
  memory/                # explicit persistence layer
  evals/                 # regression/evaluation cases
  policies/              # safety/business constraints
```

### 4. Enforce file-size and responsibility budgets

Use these as guardrails, not religion:

- Route/controller file: usually under 200 lines; no business logic.
- Service/use-case file: usually under 300 lines; one cohesive domain.
- Repository file: database queries only; no UI/API decisions.
- Frontend module: one feature or screen; split state, rendering, API calls when it grows.
- Agent prompt/skill: one job; references for detail; tools for deterministic work.

If a file grows because it has multiple reasons to change, split it before adding another feature.

### 5. Build vertical slices

Implement feature-by-feature across layers:

1. Minimal schema/persistence.
2. Repository tests.
3. Service logic.
4. API route or Agent tool.
5. Frontend/module UI.
6. Smoke test of the user journey.

Do not build all backend first and all frontend later unless the user explicitly wants that.

### 5.5. Keep all surfaces consistent

When deleting, renaming, or changing a workflow, update every surface that can still call or describe it:

- CLI parser and command dispatch.
- Web/dashboard buttons, API allowlists, and job runners.
- MCP/Agent tools and skill instructions.
- GitHub Actions, Dockerfile, Render/hosting config, env examples, and artifact names.
- Docs, README, tests, compatibility entrypoints, and generated-file discovery.

Common traps to check explicitly:

- A deleted workflow still imported by a compatibility module.
- A removed publishing/email feature still exposed by dashboard, workflow, docs, or env config.
- A port changed in Docker but not in CLI defaults or local server defaults.
- An artifact name changed in CI but not in artifact sync code.
- A dependency install path fixed in Docker but not in `requirements.txt` or local setup docs.
- A fallback user-facing summary technically works but produces low-quality or untranslated output.

### 6. Persistence and production readiness cannot be afterthoughts

For anything users pay for or depend on:

- Store durable state in a real persistence layer, not only memory or local JSON.
- Separate generated/uploaded files from database/state/config.
- Make restart behavior explicit for background tasks.
- Keep test mode and production mode separate.
- Fail closed in production for unsafe defaults: secrets, admin passwords, mock payments, bypass auth.
- Put provider-specific code behind integration seams.

### 7. Add tests early

Minimum useful test set:

- Config/test-vs-production behavior.
- Auth/permission boundary.
- Repository persistence for durable data.
- Main workflow smoke test.
- Regression tests for bugs just fixed.
- Entry-point import tests for CLI, worker, MCP/Agent server, and compatibility modules.
- Config parse tests for YAML/TOML/env examples when config structure changes.

If no test framework exists, add one before the codebase becomes complicated.

### 8. Definition of Done

A feature or refactor is not done until:

- The main user path works end-to-end.
- Durable data survives restart when required.
- Test and production modes are distinct.
- Dead compatibility code is removed or clearly justified.
- Compatibility shims import only surviving modules; removed functions warn and fail with readable errors.
- Every public surface agrees on the available commands, ports, env vars, artifacts, and workflow stages.
- README/ARCHITECTURE docs match the code.
- Full relevant checks pass, not just a convenient subset. If only a subset ran, state that clearly.
- CLI/API/Agent entrypoints import or show help successfully.

## Anti-patterns to avoid

- Trusting a summary of changes without checking the current workspace.
- One huge backend file with routes, DB, config, workers, and providers mixed together.
- One huge frontend script with global state, DOM, API, and feature logic mixed together.
- Mock payment/auth/test bypass accidentally enabled in production.
- Task state only in memory for long-running jobs.
- User/payment/history data scattered across unrelated JSON files and DB tables.
- Compatibility wrappers kept after no one imports them.
- UI and admin pages sharing accidental styles instead of a small design system.
- Adding features before creating a regression test for the bug being fixed.
- Deleting a feature from core code while leaving ghost buttons, CI steps, MCP tools, docs, or env vars.
- Saying “tests pass” when only a smaller subset ran, or when import/smoke checks still fail.
- Calling an Agent production-ready before its tools have input validation, readable error handling, and human approval gates for consequential steps.

## When more detail is needed

Read `references/architecture-checklist.md` when auditing a project or planning a serious refactor.
Read `references/agent-architecture.md` when designing Agent systems, multi-agent workflows, or Codex skills.
