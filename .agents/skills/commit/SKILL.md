---
name: commit
description: Making code commits using Git
license: MIT
compatibility: all
metadata:
  audience: maintainers
  workflow: github
---

## What I do

- Create Git commits that follow the repository conventions
- Ensure the correct subproject repo is targeted

## When to use me

Use only when the user explicitly asks to commit changes.

## Guidelines

- Never push code automatically. Only push when the user explicitly asks.
- Commit messages must include the ticket prefix from the branch name:
  - Branch `feature/9066-organization-invitations` -> Prefix `[#9066]`
- Use a clear summary line and an explanatory body.
- When committing, add co-authored by line replacing AI_AGENT with Codex/OpenCode/Claude Code and specifying MODEL-VERSION if possible:
  - `Co-authored-by: [AI_AGENT] [MODEL-VERSION] <[MODEL-VERSION]@users.noreply.github.com>`
- Do not commit test artifacts, temporary files, screenshots, or secrets.
