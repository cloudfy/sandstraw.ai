---
description: "Prepare a confirmed Sandstraw git commit for the current lifecycle stage"
name: "Sandstraw: Commit Current Stage"
agent: "agent"
argument-hint: "Optional commit scope or proposed message"
---

Prepare a commit for the current Sandstraw lifecycle stage.

1. Inspect `git status --short` and identify only the files belonging to the current stage.
2. Show the exact file list and propose a concise commit message.
3. Ask for confirmation before running `git add` or `git commit`.
4. If confirmed, create the commit and summarize the resulting commit hash and subject.
5. If not confirmed, make no repository changes and remain in the current stage.

Never commit automatically. Never include unrelated working-tree changes.
