# Development Workflow Agents

This document provides guidance for planning and managing code changes across development environments, particularly when synchronizing `main` branches with `ws-rarebox`.

## Commit Grouping Discipline

Commits are tracked one-per-feature:

- Each feature added or removed gets exactly one commit — no more, no less.
- Incremental changes (follow-up fixes, tweaks, touch-ups belonging to a feature already committed) must be **clobbered together** with that feature's existing commit: `git commit --fixup <sha>` + `git rebase -i --autosquash --root` (or `--amend` when the feature is HEAD), never a separate micro-commit.
- Mixed-concern work must be split before committing: scaffold, pure engine, runtime, CLI, lint, docs and tests are separate features and land as separate commits.
- When a refactor rewrites a feature, the rewrite clobbers into the same feature commit so history stays one-commit-per-feature.
- Never let stray files ride along in a feature commit: check `git status --short` before committing, and commit only the paths that belong to the feature.

## system/depot Auto-Release Machinery

`.dots-hooks/` (referenced by `~/dots` via `core.hooksPath=~/development/.dots-hooks`)
wires the dots checkout's `post-commit` / `post-merge` / `post-rewrite` hooks to
`~/development/system/depot/scripts/flatten-sync.sh`:

- Warning tiers: a plain dots user with no `~/development` sees nothing (log
  only); a misconfigured development stage (missing system/dots, origin
  mismatch with `~/dots`, stale depot scripts) emits a soft one-line warning
  and the optional stage is skipped — dots work is never disturbed; a loud
  warning is reserved for `kine` on the anchor `~/dots` with a misconfigured
  or missing development checkout.
- Anyone with a correctly configured development runs the release. Non-`kine`
  users release to user-named branches: depot and development are pushed to
  `u/<user>` instead of `main`. Non-kine pushes require a tty confirm. A
  release withheld after a failed test is auto-resumed (and pushed) by the
  next hook fire once the fix is in — e.g. `git commit --allow-empty` in
  `~/dots` re-fires the hook.

- Every time the `~/dots` pins move (a pull/merge, a rebase, or a publish commit),
  depot's flattened top-level submodules are re-pinned to the exact commits dots
  has checked out, committed as `flatten-sync: <names> (~/dots@<sha>)`.
- Release gates: origin of `~/dots` must match `system/dots` origin (else refuse
  with a warning); non-`kine` users get an interactive confirm (no tty → no-op);
  each *changed* submodule with runnable tests (Makefile `test:`, package.json
  test script via bun/npm, or cargo) must pass locally before anything is pushed.
  On failure the repo URL and the completion command
  (`cd ~/development/system/depot && make depot-flatten PUSH=1`) are printed.
- All green → depot is pushed and the `system/depot` gitlink here is bumped and
  pushed as its own commit. `DEPOT_FLATTEN_PUSH=0` keeps a run local.
- Log: `~/.local/state/depot-flatten.log`. A plain `git fetch` alone never
  triggers anything — pins only move via merge/rebase/commit.
## Before Synchronizing with ws-rarebox

### 1. Stage and Review All Changes

Review all uncommitted changes and organize them before synchronization:

- Identify all modified, added, and untracked files
- Group related changes by feature or bug fix
- Ensure all changes are staged or committed in logical commits
- Verify no sensitive information is included

### 2. Create a Work Summary

Create a comprehensive summary before synchronization:

- List all staged changes with brief descriptions
- Highlight unfinished work that requires attention
- Note any experimental features still in development
- Tag dependencies or TODOs that need resolution
- Document any breaking changes introduced

### 3. Document Decision Context

Prepare the context for the next developer:

- Explain why specific changes were made
- Document trade-offs made during development
- Note alternative approaches that were considered
- Provide reasons for temporary workarounds

### 4. Prepare Sync Instructions

Document exactly what needs to be synchronized:

- List specific branches that will be updated
- Note any conflicts that may occur during synchronization
- Identify files that require merge adjustments
- Tag files requiring platform-specific changes

## After Synchronization

### 1. Verify Integration

Ensure all changes integrated cleanly and work correctly:

- Run all tests to verify no regressions
- Check that builds succeed across different environments
- Validate that feature branches still integrate smoothly

### 2. Remove Outdated State

Clean up work that was completed or abandoned:

- Remove completed tasks from sprint tracking
- Delete temporary branches no longer needed
- Document decisions made during integration

### 3. Update Development Notes

Reflect the current state after synchronization:

- Update this document with new relevant information
- Document any issues encountered during sync
- Note any adjustments made to development workflow
- Capture learnings from the integration process
