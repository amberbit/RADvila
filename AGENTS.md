# AGENTS.md

This file is the source of truth for coding agents working in this local
workspace. `CLAUDE.md` is kept as a compatibility symlink to this file.

## Critical Rules

- Never pull, commit, or push unless the user explicitly asks for that exact
  Git action. These actions are always initiated by the user clearly stating
  the need to pull, commit, or push code.
- Do not revert or overwrite user changes. This workspace may already be dirty.
- When commiting, use `commit` skill.

## Development Loop

Unless the user explicitly asks for a different workflow, perform development in
a TDD loop:

1. Choose the smallest meaningful slice of behavior to change.
2. Write or update the focused test subset first.
3. Run that subset and confirm it fails with the expected error. Do not skip
   this check; an unexpected failure usually means the test is wrong or the
   current assumption is incomplete.
4. Implement the smallest change that should satisfy that test.
5. Rerun the same test subset and confirm it passes.
6. Move to the next slice of behavior and restart the loop from a failing test.

After the feature is complete, take a critical look at the written code before
calling it done. Refactor the implementation if it can be simpler, clearer,
or better aligned with local patterns and ticket requirements.

Refactor the tests too. TDD often creates extra scaffolding or overlapping tests
that are useful while driving implementation but not worth keeping. Simplify test
setup, remove redundant cases, and retain the tests that protect meaningful
behavior and regressions.

After the focused loop and refactoring pass are green, broaden validation
according to risk: related unit/component tests first, then integration or E2E
suites when the change touches shared behavior, API boundaries, routing, auth, or
user workflows.

Then run type checks before formatting. Resolve type-check issues first, because
formatting can obscure the relevant diff.

## Testing And Validation

Use the dedicated `test` skill as the source of truth for commands, working
directories, environment variables, and local service prerequisites. Do not
duplicate or improvise test commands in this file when a skill exists.

## Skills And Commands

Prefer the local skills in `.agents/skills/` when they match the task. The
`.claude/skills/` entries should be symlinks to `.agents/skills/`; if a new
agent skill is added, add the matching Claude symlink.

Common skills:

- `commit`
- `recon`
- `test`
