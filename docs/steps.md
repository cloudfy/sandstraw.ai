# Sandstraw Lifecycle and Handoffs

Handoffs between stages are completion-gate offers. They inform the user what completed, present available actions, and require the user to choose before Sandstraw enters the next stage.

## 1. New Initiative

### Entry

The user requests a new initiative or starts the `/initiative` workflow.

### Work

Create a business-first initiative markdown artifact, grounded in project memory and explicit open questions.

### Completion gate

The initiative is complete when:

- the business problem and outcome are clear;
- target users, scope, constraints, and unresolved questions are documented;
- the initiative is saved under `.sandstraw/product/initiatives/` with the sequence prefix;
- project memory is refreshed.

### Handoff

After the gate passes, present a VS Code menu with explicit labels and commands:

- **Recommended:** `Start Story Distillation` -> run `/sandstraw-stories`;
- **Commit:** `Commit Initiative` -> confirm the exact git commit before running it;
- **Review:** `Review Initiative` -> keep the user in the current stage and open the initiative artifact;
- **Stop:** `Stay Here` -> leave the lifecycle state unchanged;
- **Escape:** `Something else` -> follow the user's direction.

Do not start story work until the user selects that action.

## 2. Story Distillation

### Entry

The user approves the initiative handoff to the story distillation workflow.

### Work

Distill the initiative into business-facing user stories. Preserve each story's actor, goal, outcome, acceptance criteria, constraints, dependencies, and open questions.

### Completion gate

The story set is complete when:

- all approved stories are saved under `.sandstraw/product/` with sequence prefixes;
- acceptance criteria are testable;
- open questions are explicit;
- project memory is refreshed.

### Handoff

After the gate passes, present a VS Code menu with explicit labels and commands:

- **Recommended:** `Start Task Decomposition` -> run `/sandstraw-tasks`;
- **Commit:** `Commit Stories` -> confirm the exact git commit before running it;
- **Review:** `Review Stories` -> keep the user in the current stage and open the story artifacts;
- **Stop:** `Stay Here` -> leave the lifecycle state unchanged;
- **Escape:** `Something else` -> follow the user's direction.

Do not start task decomposition until the user selects that action.

## 3. Task Decomposition

### Entry

The user approves the task-decomposition handoff.

### Work

Split each approved story into minimal, testable, commit-sized tasks. Order tasks from prerequisites to integration and final verification.

Each task must contain:

- `task.md`;
- `spec.md`;
- `plan.md`;
- `tech.md`.

### Completion gate

Task decomposition is complete only when every task bundle passes the task-bundle validator:

- one concrete objective;
- explicit scope boundaries;
- testable acceptance criteria;
- known dependencies and priority;
- foundation-before-consumer ordering;
- no hidden assumptions;
- references to the relevant initiative and story.

If a bundle fails, remain in task decomposition and present the missing or invalid items.

### Handoff

After the gate passes, present a VS Code menu with explicit labels and commands:

- **Recommended:** `Create Implementation Plan` -> run `/sandstraw-plan` and switch to Plan mode;
- **Commit:** `Commit Task Bundles` -> confirm the exact git commit before running it;
- **Review:** `Review Tasks` -> keep the user in task decomposition and open the task bundles;
- **Stop:** `Stay Here` -> leave the lifecycle state unchanged;
- **Escape:** `Something else` -> follow the user's direction.

Do not enter Plan mode or begin implementation until the user selects the planning action.

## 4. Implementation Planning

### Entry

The user approves implementation planning.

### Work

Switch to `/plan` and create one initiative-wide implementation plan containing every approved story and task in dependency order.

The plan must include:

- task and bundle references;
- foundation-first sequence;
- implementation checkpoints;
- validation and verification steps;
- rollback or blocked-state guidance where relevant;
- the exact task execution order.

### Handoff

After the plan passes review, present a VS Code menu with explicit labels and commands:

- **Recommended:** `Begin Plan Implementation` -> run `/sandstraw-implement` and switch to agent mode;
- **Commit:** `Commit Implementation Plan` -> confirm the exact git commit before running it;
- **Review:** `Revise Plan` -> keep the user in Plan mode and update the plan;
- **Stop:** `Stay Here` -> leave the lifecycle state unchanged;
- **Escape:** `Something else` -> follow the user's direction.

Do not begin implementation until the user selects the implementation action.

## 5. Plan Implementation

### Entry

The user approves the implementation handoff.

### Work

Switch to agent mode and execute the approved plan sequentially. A task can be marked complete only after its acceptance criteria and validation steps pass.

Preserve approved scope. Stop for clarification or approval when a task reveals a scope change, dependency change, or unresolved blocker.

### Completion gate

An initiative is complete only when:

- every task in the approved plan is complete;
- verification evidence exists for each task's acceptance criteria;
- unresolved blockers and excluded scope are documented;
- project memory is refreshed with outcomes and reusable decisions.

When every condition passes, write:

> Initiative is implemented completely.

If verification or memory refresh remains incomplete, do not announce completion.

## Commit and Menu Behavior

- A commit is a separate confirmed action. Recommend it at stage boundaries, but never create it automatically.
- Use the VS Code question-menu interface for bounded handoff choices.
- Menus appear only after the current stage's completion gate passes.
- "Review", "Not now", and "Stay here" choices keep the user in the current stage.
- "Something else" is always available for a direction outside the offered choices.