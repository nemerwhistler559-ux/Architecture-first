# Architecture First

`software-architecture-first` is a Codex skill for designing maintainable software and agent systems before implementation begins. It emphasizes clear module boundaries, durable data ownership, vertical slices, cross-surface consistency, and evidence-based validation.

## Contents

- `SKILL.md` — core workflow and trigger description
- `agents/openai.yaml` — Codex interface metadata
- `references/architecture-checklist.md` — review and refactoring checklist
- `references/agent-architecture.md` — guidance for agent and multi-agent systems

## Install

Copy this repository into your Codex skills directory as `software-architecture-first`:

```text
~/.codex/skills/software-architecture-first/
```

Restart Codex if the skill is not detected immediately.

## Use

Invoke the skill explicitly with:

```text
$software-architecture-first
```

Codex may also invoke it automatically when a request involves starting a project, adding a major feature, reviewing architecture debt, or restructuring a growing codebase.
