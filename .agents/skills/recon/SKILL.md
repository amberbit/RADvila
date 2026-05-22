---
name: do-project-recon
description: Run project-wide reconnaissance, with an optional quick mode and deeper non-main branch review plus colleague cross-check.
license: MIT
compatibility: all
metadata:
  audience: maintainers
  workflow: github
---

## What I do

- Immediately dispatch a colleague recon request first (auto-submit by default)
- Run project-wide reconnaissance in parallel with colleague recon
- Detect current branch and decide whether deep branch review is required
- On feature/non-main branches, do a deeper "what we've been cooking" review
- Summarize findings clearly for the user

## When to use me

Use this at the start of a session or when the user asks for recon or a summary of current changes.

### Recon depth modes

- Default mode: full recon (project-wide + deeper non-main branch review when applicable).
- Optional mode: quick recon when the user explicitly asks for "quick recon" (or clearly asks for a short/light pass).
- Mirror the selected depth mode in the colleague request (quick stays quick, full stays full).
- In quick recon mode:
  - still read `AGENTS.md` (or the compatibility `CLAUDE.md` symlink),
  - still check branch and working tree status,
  - still do colleague cross-check unless user says not to,
  - keep findings concise and high-signal,
  - skip deep file-by-file/module-by-module drilling and long risk inventories unless a major red flag appears.

Quick mode request examples:
- "do a quick recon"
- "quick recon only, keep it brief"

Full mode request examples:
- "run recon"
- "do a full recon with detailed findings"

## Example flow

1. Read `AGENTS.md` (or the compatibility `CLAUDE.md` symlink).
2. Unless the user explicitly asks not to, immediately send a recon request to the colleague AI (auto-submit by default), explicitly telling them to run their own recon skill and not bounce a recon request back.
3. Start your own project-wide recon right after sending the colleague request so both recons run in parallel.
4. Check the current branch.
5. If branch is not `main`, run deeper "what we've been cooking" review.
6. Incorporate colleague findings (independent perspective, disagreements, blind spots, risks).
7. Summarize final findings for the user.

## Guidelines

- Never run `git pull`, `git push`, or `git fetch` during recon.
- Never execute application code, not even tests during recon.
- Keep recon local-only for Git data (working tree, local branches, local history, local diffs).
- If the current branch matches `feature/TICKETNUMBER-*`, `hotfix/TICKETNUMBER-*`, or `bug/TICKETNUMBER-*`, treat `TICKETNUMBER` as a GitHub issue number and fetch it via GitHub CLI from GitHub issues before diffing or reading code.
- Always start with a broad project-wide pass. Do not jump directly into one subproject unless the user asked for it.
- Mainline branch names to treat as baseline (no deep "what we've been cooking" requirement): `main`.
- On non-mainline branches, include:
  - branch-vs-base comparison (`base...HEAD`),
  - key files and modules touched,
  - risky areas and likely regressions,
  - missing tests or validation gaps,
  - next implementation checkpoints.
- Use branch comparison (e.g., `base...HEAD`) instead of only working tree diffs.
