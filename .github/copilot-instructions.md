# Sandstraw Copilot Instructions

## Purpose

Use this repository as a product-to-implementation workflow for Sandstraw rather than as a traditional app codebase. The repo is organized around business discovery, user stories, task bundles, and workflow automation for GitHub Copilot.

## Repository architecture

The big picture is that the project is a plugin/workflow system with a clear separation between business intent and implementation detail:

- `.sandstraw/` is the working memory and state for the product lifecycle.
  - `.sandstraw/product/initiatives/` stores initiatives, stories, and task bundles.
  - `.sandstraw/project-memory.md` and `.sandstraw/project-memory-summary.md` carry durable project context.
  - `.sandstraw/state.json` tracks sequence metadata and monitor settings.
- `agents/` contains orchestrator and workflow agents that coordinate initiative/story/task progression.
- `hooks/` contains repository-side guardrails such as the task-bundle validator.
- `skills/` contains specialized workflow skills such as initiative creation, story splitting, and memory refresh.
- `scripts/` contains repository maintenance scripts; the current repo script is PowerShell-based.
- `plugin.json` declares the plugin metadata, agents, and hooks. When adding workflow capability, keep the public plugin surface in sync here.
- `src/` is minimal and currently only contains a placeholder Python file; this repo does not have a large application layer or a typical service architecture.

The core design constraint is simple: business-facing artifacts stay in `.sandstraw/product`, while implementation details live in task bundles and code changes, not inside initiative or story files.

## Workflow conventions

This repository expects a layered workflow:

1. Initiative: business context, stakeholders, constraints, outcomes.
2. Story: user value and acceptance criteria.
3. Task: actionable implementation scope with a ready-to-execute bundle.

A task is not implementation-ready until it includes the full task bundle. The preferred layout is:

```text
.sandstraw/product/initiatives/<initiative-slug>/<story-slug>/<task-slug>/
  task.md
  spec.md
  plan.md
  tech.md
```

When creating or updating tasks:

- Keep initiative files business-facing and non-technical.
- Keep story files value-focused and acceptance-oriented.
- Keep task files implementation-oriented: scope, contracts, decisions, sequencing.
- Do not begin implementation when the task bundle is incomplete.
- Refresh project memory after significant initiative, story, or task changes.
- Prefer small, dependency-ordered tasks over broad multi-concern work.

The repo’s own validator and orchestrator documents state this explicitly: tasks require `task.md`, `spec.md`, `plan.md`, and `tech.md` before they are treated as ready for coding.

## Build, test, and lint commands

This repository does not currently define a standard build/test/lint pipeline in a root manifest such as `package.json`, `pyproject.toml`, `Makefile`, or CI configuration.

There are no configured unit tests or lint commands for the repo as a whole, so there is no single-test command to run in the normal sense.

Use repo-specific validation commands that exist in this project:

```powershell
pwsh ./scripts/sandstraw_change_monitor.ps1
```

This script checks working-tree drift against the Sandstraw ownership model and is the closest project-native validation command available.

For sanity checks during work, the standard repo-level validations are:

```powershell
git status --short
git diff --stat
```

If a future feature introduces a language-specific project with its own toolchain, follow that project’s local commands instead of inventing a generic workflow here.

## Key conventions specific to this codebase

- Use PowerShell for automation and repository scripts; the repo explicitly prefers PowerShell over Python for scripting tasks.
- Do not add Python files to this repo unless there is a very specific reason and the surrounding project already uses Python.
- Treat the `.sandstraw` directory as the project’s source of truth for product workflow context, not as incidental metadata.
- Use file read/write/edit tools for `.sandstraw` setup, state counters, initiatives, stories, task bundles, and project memory.
- Do not use terminal or PowerShell commands for normal lifecycle artifact operations.
- Use terminal tools only for explicit validation or an independently confirmed git mutation.
- Never commit, push, create a remote branch, or open a PR automatically.
- Keep the task bundle grouped in one task directory; do not split the implementation bundle across sibling folders unless a compatibility requirement forces it.
- Respect foundation-before-consumer ordering when creating multiple tasks under one story.
- If adding or editing workflow components, keep the plugin manifest (`plugin.json`) aligned with agent and hook registrations.
- When repository changes are broad or drift from the product lifecycle is suspected, run the Sandstraw monitor script to review unmapped changes.

## Minimal guidance for future Copilot sessions

- Start by checking whether the user is working at the initiative, story, or task layer.
- If a task is being prepared for implementation, validate the presence of `task.md`, `spec.md`, `plan.md`, and `tech.md` before editing code.
- Prefer business/workflow artifacts over ad hoc repository changes.
- Keep memory current by updating `.sandstraw/project-memory.md` after meaningful changes.
- Do not treat this repo like a service application; it is a workflow and plugin repository with product-process artifacts at its center.

## Existing AI-assistant guidance already incorporated

This repo does not currently contain other assistant configuration files such as `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, `.windsurfrules`, or `CONVENTIONS.md`; the repo-specific guidance here is the authoritative Copilot instructions for this workspace.

