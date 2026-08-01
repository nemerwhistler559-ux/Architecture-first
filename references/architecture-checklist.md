# Architecture Checklist

Use this checklist when planning, reviewing, or refactoring a software product.

## 0. Evidence and scope

- Verify the active project root before reading or changing files.
- Use current files as the source of truth: inspect status, diffs, configs, and entrypoints.
- Do not treat another agent's summary, stale docs, or the user's remembered change list as proof.
- Report discrepancies explicitly: implemented, partially implemented, claimed but absent, or broken.
- Distinguish environment constraints from project defects, and prove which one applies.

## 1. Product surfaces

- List every surface: landing page, app UI, admin UI, desktop wrapper, API, worker, CLI, mobile, Agent.
- Define which surface owns which user journey.
- Keep admin/backend tools separate from the public frontend unless explicitly integrated.
- For every surface, list its commands/actions, ports, env vars, artifact paths, and public promises.

## 2. Backend boundaries

Routes/controllers should:

- Parse HTTP inputs.
- Call services.
- Return responses.
- Avoid DB queries and provider SDK details.

Services should:

- Represent business use cases.
- Coordinate repositories/integrations/workers.
- Own permissions and state transitions.

Repositories should:

- Encapsulate SQL/database access.
- Return simple domain dictionaries/objects.
- Avoid HTTP exceptions, UI text, provider calls.

Integrations should:

- Isolate provider-specific SDKs and credentials.
- Expose small stable functions to services.
- Have mock/test implementations or clear not-configured behavior.

Workers should:

- Persist task state.
- Handle restart/interruption semantics.
- Write durable results through services/repositories, not ad hoc files.

## 3. Frontend boundaries

Split by feature and responsibility:

- `api/`: request wrappers, auth headers, response normalization.
- `app/`: bootstrapping, app state, routing/shell.
- `modules/<feature>/`: feature-specific UI and behavior.
- `ui/`: reusable components/layout primitives.
- `styles/`: tokens, base styles, shared components.

Avoid feature modules mutating unrelated screens directly. If using vanilla JS, use one namespace/event bus instead of uncontrolled globals.

## 4. Data ownership

For each data type, write down the owner:

| Data | Owner | Store | Backup/migration needed? |
| --- | --- | --- | --- |
| Users | auth/user repository | DB | yes |
| Memberships | membership service | DB | yes |
| Payments | payment service | DB + provider webhook | yes |
| Long tasks | task store/queue | DB/queue | yes |
| Uploaded files | file/session service | filesystem/object storage | maybe |
| Transcript/history | history repository | DB + files for assets | yes |

Do not let critical data live only in memory, browser localStorage, or scattered JSON unless explicitly disposable.

## 5. Runtime modes

Define behavior for:

- Test/dev: mock providers allowed, auth bypass allowed only if intentional, visible dev codes allowed.
- Production: no mock payment confirmation, no default secrets, auth enforced, configured CORS, provider credentials required for paid flows.

Production should fail fast when unsafe defaults are detected.

## 6. Feature implementation template

For every new feature:

1. Add or update schema/migration.
2. Add repository function and tests.
3. Add service use case.
4. Add route/tool boundary.
5. Add frontend module/screen.
6. Add smoke test or manual verification script.
7. Update docs.

## 7. Refactor template

When splitting a large file:

1. Freeze behavior with tests/smoke checks first.
2. Identify clusters: config, routes, services, DB, integrations, UI helpers.
3. Move one cluster at a time.
4. Keep imports explicit.
5. Delete compatibility shims after confirming no references.
6. Check all public surfaces for ghost actions or stale docs.
7. Run static checks, entrypoint imports, config parse checks, and main workflow smoke tests after each chunk.

## 8. Cross-surface consistency

When a feature is added, removed, renamed, or moved, audit these surfaces:

| Surface | Check |
| --- | --- |
| CLI | Parser choices, dispatch, help text, removed flags |
| Dashboard/UI | Buttons, API allowlists, job runners, status cards |
| Agent/MCP | Tool names, input validation, try/except, user-facing errors |
| CI/automation | Branch filters, steps, artifact names, env vars |
| Runtime packaging | Dockerfile, hosting config, ports, install command |
| Config | YAML nesting, env examples, default values, cache behavior |
| Compatibility | Legacy modules import only surviving symbols and warn clearly |
| Docs/tests | README, architecture docs, test expectations, smoke scripts |

Common regressions:

- Changing a Docker port but leaving the CLI/server default on the old port.
- Removing email/publishing code but leaving workflow steps, dashboard actions, or config status checks.
- Renaming CI artifacts without updating artifact sync code.
- Keeping a compatibility module that imports deleted modules at import time.
- Fixing package installation in one path while `requirements.txt`, editable install, or local docs still disagree.

## 9. Validation report

State exactly what ran:

- Static checks: formatter/linter/type checker.
- Tests: full suite or named subset.
- Entrypoints: CLI help, server import, worker import, MCP/Agent import.
- Config parsing: YAML/TOML/env example smoke.
- Main workflow smoke: the thinnest end-to-end user path.

If a check cannot run, say why and whether that is an environment limitation or a project gap.

## 10. Review questions

- Can a new developer find where to change a feature in under 2 minutes?
- Can user-paid state survive restart/deploy?
- Can the app run in test mode without risking production behavior?
- Is every external provider behind a seam?
- Are there tests for the most important state transitions?
- Are filenames and folders explaining responsibilities clearly?
- Are all public surfaces consistent after the change?
- Did you verify the current workspace rather than relying on remembered state?
