---
description: "Continue the Sandstraw lifecycle from approved stories to implementation task bundles"
name: "Sandstraw: Start Task Decomposition"
agent: "sandstraw-orchestrator"
argument-hint: "Optional story path"
---

Start Task Decomposition for the approved user stories.

1. Read the selected story artifacts, initiative context, and project memory.
2. Invoke the product-task-split workflow.
3. Create ordered, commit-sized task bundles with task.md, spec.md, plan.md, and tech.md.
4. Run the task-bundle validation rules.
5. Stop at the task-decomposition completion gate.
6. Present the explicit VS Code handoff menu: Create Implementation Plan, Commit Task Bundles, Review Tasks, Stay Here, or Something else.

Do not enter Plan mode or create a commit unless the user selects that action.
