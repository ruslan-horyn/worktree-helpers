---
name: launch-sprint
description: >
  This skill should be used when the user asks to "launch stories", "start sprint",
  "run stories in parallel", "launch sprint stories", "create worktrees for sprint",
  "uruchom stories", or wants to create git worktrees for multiple sprint stories
  simultaneously. Accepts optional story keys as arguments (e.g., "3-17 3-16").
version: 2.0.0
---

# Launch Sprint Stories

Analyze the epic in progress, determine which stories can run in parallel, and create
git worktrees for each using `wt -n`. The user handles launching Claude Code sessions
in the created worktrees manually.

## Usage

```
/launch-sprint 3-17 3-16
/launch-sprint              # auto-detect all ready-for-dev stories
```

## Argument Parsing

Parse story keys from skill arguments. Accepted formats:

- Space-separated: `3-17 3-16`
- Comma-separated: `3-17, 3-16`
- Full key: `3-17-fix-fzf-esc-cancellation-silently-ignored`
- Mixed: `3-17, 3-16-fix-wt-check-showing-help-instead-of-update-status`

Normalize all to the short key format (e.g., `3-17`).

## Workflow

### Step 1 — Load Sprint Status

1. Read `docs/implementation-artifacts/sprint-status.yaml`
2. Find all entries in `development_status` with value `ready-for-dev`
3. These are the candidate stories for launch

### Step 2 — Determine Parallelizable Stories

1. Filter `development_status` to only keys with `ready-for-dev` status
2. Skip epic-level keys (those that start with `epic-`)
3. If arguments were provided, further filter to only those story keys
4. If no arguments: select all `ready-for-dev` stories automatically

Present the execution plan:

```
Epic 3 — Parallel Launch Plan

Stories to launch:
  3-17 — fix-fzf-esc-cancellation-silently-ignored

Total: 1 story
Ready for dev: 3-17

Proceed? [confirm with user]
```

### Step 3 — Preflight

1. Run `git fetch origin --prune`
2. Verify the main repo is on a clean state (warn if uncommitted changes)

### Step 4 — Create Worktrees

For each story (in order):

1. Derive branch name from story key: `story-{key}`
   - Example: `3-17-fix-fzf-esc-cancellation-silently-ignored` → `story-3-17-fix-fzf-esc-cancellation-silently-ignored`
   - **No slashes in branch names** — slashes create nested directories in worktreesDir
2. Check if worktree already exists: run `git worktree list --porcelain` and search
   for the branch
3. If exists: log `EXISTS: {key} → <path>` and note the path
4. If not: create via `wt -n <branch>` by running:
   ```bash
   source <repo_root>/wt.sh && wt -n <branch>
   ```
   where `<repo_root>` is the git toplevel directory.
5. The `created` hook (`.worktrees/hooks/created.sh`) automatically runs
   `pnpm install` in the new worktree

### Step 5 — Report

After all worktrees are created, report to the user:

```
Launched N worktrees:
  3-17 → /path/to/worktrees/story-3-17-fix-fzf-esc-cancellation-silently-ignored

Next steps:
  cd <worktree-path> && claude "/sprint-orchestrator 3-17"
```

## Key Details

- **Sprint status**: `docs/implementation-artifacts/sprint-status.yaml` — sole source of truth for stories and statuses
- **Branch naming**: `story-{key}` — NO slashes (slashes create nested directories)
- **Story key format**: `{epic}-{story}-{kebab-title}` (e.g., `3-17-fix-fzf-esc-cancellation-silently-ignored`)
- **Hook setup**: the `created` hook runs `pnpm install` in the new worktree
- **Hooks directory**: `.worktrees/hooks` is auto-symlinked by `_symlink_hooks` in `wt.sh`
- **Parallelism control**: pass fewer story keys to limit concurrent sessions
- **Permissions**: `.claude/settings.json` is git-tracked — all worktrees inherit
  tool permissions automatically
- **`.worktrees/` is gitignored** — hook changes do not appear in `git status`
