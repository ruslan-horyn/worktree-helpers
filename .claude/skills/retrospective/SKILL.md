---
name: retrospective
description: >
  This skill should be used when the user asks to "run retrospective", "sprint retro",
  "close sprint", "review sprint", "what went well", "sprint review", "finish sprint",
  or wants to analyze a completed epic's stories, capture learnings, and formally
  close it. Accepts an optional epic number as argument (e.g., "3").
version: 2.0.0
---

# Epic Retrospective

Analyze the in-progress epic, capture learnings (what went well / what to improve), define
action items, generate a retrospective document, and formally close the epic.

## Usage

```
/retrospective 3
/retrospective          # auto-detect the in-progress epic
```

## Argument Parsing

Optional epic number from skill arguments. Accepted formats:

- Bare number: `3`
- With prefix: `Epic 3`, `epic-3`

If no argument: use the epic with `status: "in-progress"` in `development_status`.
If no in-progress epic, use the most recently completed epic (last `done` epic key).

## Workflow

### Step 1: Load Epic Data

1. Read `docs/implementation-artifacts/sprint-status.yaml`
2. Identify target epic from argument or auto-detect (`epic-N: in-progress`)
3. Extract all story keys belonging to that epic (keys matching `N-*` pattern, excluding `epic-*` keys)
4. Count: done stories, ready-for-dev stories, backlog stories
5. Verify the epic has at least 1 `done` story

Present summary:

```
Epic 3 Retrospective — "Quality, Polish & Distribution"
Stories: {done_count}/{total_count} completed
Remaining: {ready_for_dev + backlog count}
```

### Step 2: Compute Metrics

Calculate and present:

| Metric | Value |
|--------|-------|
| **Stories completed** | {done_count} / {total_count} |
| **Stories remaining** | {remaining_count} |
| **Completion rate** | {done_count}/{total_count} = X% |

**Story analysis:** For each completed story, note the category (bug fix, feature, UX improvement, etc.)
and summarize the types of work done in this epic.

### Step 3: Facilitate Retrospective

Use AskUserQuestion to gather input on each category:

**Question 1 — What went well?**
Offer 3-4 options based on epic data analysis (e.g., "High completion rate",
"Good story sizing", "No major blockers"), plus free text via "Other".

**Question 2 — What to improve?**
Offer 3-4 options based on patterns spotted (e.g., "Story dependencies",
"Scope of stories", "Testing coverage"), plus free text.

**Question 3 — Action items for next epic?**
Offer 2-3 concrete suggestions based on the "improve" answers, plus free text.

### Step 4: Generate Retrospective Document

Save to: `docs/retrospectives/epic-{N}-retro.md`

Template:

```markdown
# Epic {N} Retrospective

**Date:** {today}
**Epic:** {epic_title}

## Stories in Epic

| Story Key | Title | Status |
|-----------|-------|--------|
{for each story in epic}
| {story_key} | {title} | {status} |
{end for}

## Metrics

| Metric | Value |
|--------|-------|
| Stories completed | {done}/{total} ({X}%) |
| Stories remaining | {remaining} |

## What Went Well

{user answers from Step 3}

## What to Improve

{user answers from Step 3}

## Action Items for Next Epic

{user answers from Step 3, formatted as checklist}
- [ ] {action item 1}
- [ ] {action item 2}
```

### Step 5: Close Epic

1. **Update `docs/implementation-artifacts/sprint-status.yaml`:**
   - Set `epic-{N}` → `done`
   - Set `epic-{N}-retrospective` → `done`
   - Set the next epic status → `in-progress` (if applicable)

2. Present the updates:

```
Epic {N} closed.
  Status: done
  Retro doc: docs/retrospectives/epic-{N}-retro.md

  Next epic: Epic {N+1} — {title}
  To start next story: /launch-sprint
```

## Key Details

- **Single data source:** `docs/implementation-artifacts/sprint-status.yaml` — all status tracking
- **Story keys:** Format `{epic}-{story}-{kebab-title}` (e.g., `3-17-fix-fzf-esc-cancellation-silently-ignored`)
- **Retrospective docs:** `docs/retrospectives/epic-{N}-retro.md`
- **Epic closure:** Setting `epic-{N}: done` and `epic-{N}-retrospective: done` is the formal close action
- **Remaining stories:** If stories remain `ready-for-dev` or `backlog` in the epic, note them but still close if retrospective is the goal

## Error Handling

| Scenario | Action |
|----------|--------|
| No in-progress epic found | Check for most recently completed epic, or ask user for epic number |
| Epic has 0 completed stories | Warn user, offer to close anyway or abort |
| Retrospective doc already exists | Ask user: overwrite or create versioned copy |
| sprint-status.yaml missing | Direct user to check `docs/implementation-artifacts/` |
