---
description: "Continue the Sandstraw lifecycle from an approved initiative to user stories"
name: "Sandstraw: Start Story Distillation"
agent: "sandstraw-orchestrator"
argument-hint: "Optional initiative path"
---

Start Story Distillation for the approved initiative.

1. Read the initiative artifact and project memory.
2. Invoke the product-userstory-reader and product-userstory-write workflows.
3. Save business-facing user stories and refresh project memory.
4. Stop at the story completion gate.
5. Present the explicit VS Code handoff menu: Start Task Decomposition, Commit Stories, Review Stories, Stay Here, or Something else.

Do not start task decomposition or create a commit unless the user selects that action.
