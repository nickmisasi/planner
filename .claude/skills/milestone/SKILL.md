name: milestone
description: Complete the current work as a milestone and start fresh for the next phase. Archives current idea files, including `IMPL_ORCHESTRATION_PLAN.md` when present, closes out affected worktrees with final local commits, archives repo-local `.planning/PLAN.md` files into milestone folders, writes a summary, and resets working files. Use when the user wants to mark a phase of work as done and move to the next.
---

Complete the current work on an idea as a milestone. Archive all current planning files (spec, research, assumptions, session, spikes, and `IMPL_ORCHESTRATION_PLAN.md` if present) into a milestone folder, close out affected implementation worktrees with final local commits, archive repo-local `.planning/PLAN.md` files into milestone folders inside each worktree, write a summary, and reset working files so the next phase starts clean — while preserving full historical context.

## Instructions

When the user invokes `/milestone`, follow these steps:

### 1. Ensure Context is Loaded
If you haven't already loaded the current idea's files, read them now:
- `spec.md`
- `session.md`
- `assumptions.md`
- `research.md`
- `IMPL_ORCHESTRATION_PLAN.md` (if it exists)
- `MILESTONES.md` (if it exists — this means prior milestones already exist)

If no idea is currently active, trigger the `/continue` skill first to select one.

### 2. Draft the Milestone Summary
Before archiving, synthesize the current state into a milestone summary. Read `session.md` and `spec.md` to draft:

- **Milestone name**: A short descriptive name (e.g., "POC Validation", "Core API Implementation")
- **Slug**: URL-safe version (e.g., "poc-validation", "core-api")
- **Summary**: 2-4 sentences capturing what was accomplished
- **Outcome**: One of `completed`, `partial`, or `pivoted`
- **Key outcomes**: Bullet list of concrete deliverables or validations
- **Key decisions**: Carried from session.md
- **What carries forward**: What context/decisions/constraints feed into the next milestone

Present this to the user for confirmation via `AskUserQuestion`. Let them adjust the name, summary, or any details.

### 3. Prepare Worktree Closeout
Before mutating anything, identify the affected worktrees from `session.md`.

For each affected worktree:
- Check whether `.planning/PLAN.md` exists from an earlier `/implement` run
- Inspect whether there are outstanding tracked or untracked changes
- Preserve enough context to return and close out that worktree after the milestone number is assigned

Also preserve the contents of `IMPL_ORCHESTRATION_PLAN.md` if it exists so it can be written into the archived milestone folder even if the CLI does not handle that file automatically.

### 4. Run the CLI Command
Once confirmed, archive the milestone in the planning repo:

```bash
python3 bin/planning complete-milestone \
  --project <project-slug> \
  --idea <idea-slug> \
  --name "<Milestone Name>" \
  --slug "<milestone-slug>" \
  --summary "<2-4 sentence summary>" \
  --outcome <completed|partial|pivoted>
```

This will:
- Copy current files into `milestones/mN-<slug>/`
- Create a `SUMMARY.md` placeholder in the archive
- Create/update `MILESTONES.md` at the idea root
- Reset working files from templates
- Update the registry with the new milestone number

After the CLI completes:
- If `IMPL_ORCHESTRATION_PLAN.md` existed before archiving, write the preserved contents to `milestones/mN-<slug>/IMPL_ORCHESTRATION_PLAN.md`
- Treat that archived file as part of the milestone artifacts
- Remove or leave absent the idea-root `IMPL_ORCHESTRATION_PLAN.md` unless the user explicitly wants to carry it forward into the next milestone

### 5. Close Out the Affected Worktrees
Now return to each affected worktree and perform milestone closeout there.

For each affected worktree:

1. Create a repo-local archive folder for the repo plan:
   - Path: `.planning/milestone-<N>-<slug>/`
2. If `.planning/PLAN.md` exists:
   - Move it to `.planning/milestone-<N>-<slug>/PLAN.md`
   - Treat that moved file as the archived implementation plan for this milestone in that repo
3. Review the remaining worktree changes with git
4. If there are any remaining changes after the plan archive move, create a final local commit that captures the milestone closeout work
   - Include the archived `.planning` plan move plus any remaining implementation changes
   - Follow the repo's existing commit message style
   - Do not push
5. If there are no remaining changes, report that no final worktree commit was needed

The goal is that each affected repo has:
- A preserved repo-local plan for the completed milestone
- A final local commit checkpoint for any remaining milestone work
- No automatic push

### 6. Write the Full SUMMARY.md
The CLI creates a placeholder. Now write the full `SUMMARY.md` in the archived milestone directory with the detailed content you drafted in step 2:

```markdown
# Milestone N: <Name>

> **Completed:** <date>
> **Outcome:** completed | partial | pivoted

## Summary
<2-4 sentences>

## Key Outcomes
- <Concrete deliverable or validation 1>
- <Concrete deliverable or validation 2>

## Key Decisions
- <Decision 1 — carried from session.md>
- <Decision 2>

## What Carried Forward
- <Context that the next milestone needs>
- <Constraints or decisions that affect future work>

## Artifacts
- <Links to PRs, worktrees, or external artifacts from this milestone>
- `IMPL_ORCHESTRATION_PLAN.md` (if implementation orchestration was part of this milestone)
- Archived repo-local `.planning/milestone-<N>-<slug>/PLAN.md` files (if `/implement` was used)
- Final local worktree commit(s) created during milestone closeout (if needed)
```

### 7. Update MILESTONES.md
The CLI creates a basic entry. Now update `MILESTONES.md` to replace the placeholder summary with the real summary text. This file is what future agents read first — make it informative enough that they don't need to dig into the archived files for normal work.

### 8. Check Future Milestones Backlog
Before seeding the next milestone, check `MILESTONES.md` for a `## Future Milestones` section. If future milestone ideas exist:

1. Present them to the user: "You have these future milestone ideas queued up: F1: <name>, F2: <name>, ..."
2. Ask: "Would you like to promote one of these to the next milestone, or start fresh?"
3. If the user picks one:
   - Use its name and description to seed the next milestone's `spec.md` Background section
   - Remove the entry from the `## Future Milestones` section (or mark it as `→ promoted to milestone N`)
4. If the user declines, proceed normally

### 9. Seed the Next Milestone
The working files have been reset to templates. Now seed them with context from the completed milestone:

1. **session.md**: Update with:
   - Current Phase: `idea` or `researching`
   - Summary: "Starting milestone N+1. Previous milestone (<name>) completed on <date>. See MILESTONES.md for context."
   - Reference to MILESTONES.md in Context Links
   - Carry forward any worktrees that are still relevant

2. **spec.md**: If the user has context for the next milestone (or a promoted future milestone), seed the Background section with the relevant context. Otherwise leave as template.

### 10. Update Registry
The CLI already bumps `current_milestone`. Additionally update the idea status if appropriate:
```bash
python3 bin/planning update-registry \
  --project <project-slug> \
  --idea <idea-slug> \
  --field status \
  --value <new-status>
```

Typical status after completing a milestone:
- If more milestones planned: `researching` or `drafting`
- If the idea is fully done: `done`

### 11. Present Next Steps
Tell the user:
- What milestone was archived and where
- Which worktrees received final local commits
- Which worktrees had their repo-local plan archived to `.planning/milestone-<N>-<slug>/PLAN.md`
- That working files have been reset
- Suggest next actions:
  - `/research` to start gathering info for the next milestone
  - `/iterate` to begin spec refinement
  - `/continue` to come back later

### Important Notes
- **The MILESTONES.md file is the primary context mechanism.** Future agents read this first. Make it good.
- **Don't lose worktree info.** If the idea has active worktrees, carry them into the new session.md.
- **Milestone numbering is automatic.** The CLI handles `m1`, `m2`, etc.
- **Use `--keep-files` if the user wants to carry files forward** instead of resetting. This is useful when the next milestone builds directly on the current spec.
- **Archive `IMPL_ORCHESTRATION_PLAN.md` explicitly.** Do not assume the CLI will preserve it unless you have verified that behavior.
- **Archive repo-local plans explicitly.** Do not assume target repos will preserve `.planning/PLAN.md` history unless you move it into `.planning/milestone-<N>-<slug>/PLAN.md`.
- **Final worktree commits are local only.** The closeout commit is for preservation and review; do not push unless the user explicitly asks.
