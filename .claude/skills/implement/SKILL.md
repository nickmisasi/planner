---
name: implement
description: Convert a spec into detailed repo-local implementation plan(s) plus an idea-local orchestration plan for agent-driven development. Outputs to target repo `.planning/PLAN.md` file(s) and the idea's `IMPL_ORCHESTRATION_PLAN.md`. Use when a spec is ready and the user wants to move to implementation.
---

Convert a refined spec into thorough implementation plans that an orchestrating agent and its coding sub-agents can execute against. The detailed, file-oriented plan(s) live in the target repo worktree(s), and the high-level execution sequencing plan lives in the planning repo's idea folder.

## Instructions

When the user invokes `/implement`, follow these steps:

### 1. Ensure Context is Loaded
Read the current idea's files:
- `spec.md`
- `research.md`
- `assumptions.md`
- `session.md`
- `IMPL_ORCHESTRATION_PLAN.md` (if it already exists — use it as prior context when regenerating or refining the implementation plan)

Also read:
- `projects/<project>/project.yaml` — to get the target repo URL(s)
- `projects/<project>/context.md` — for known architecture context

If no idea is currently active, trigger the `/continue` skill first to select one.

**Gate check:** The idea should be in `ready` or `review` status. If it's still `drafting` or `iterating`, warn the user and suggest running `/iterate` first. Proceed only if they confirm.

### 2. Deep-Dive the Target Repo (Mandatory)

Spawn an `explorer` agent to analyze the target repository. This is **not optional** — the implementation plan must be grounded in the actual codebase structure.

Use the repo's `local_path` from `project.yaml` (or the worktree path from `session.md` if active). Point the explorer at that directory — no cloning needed.

Give the explorer a focused brief based on the spec:

```
Explore <repo> with the goal of informing an implementation plan for: <1-2 sentence spec summary>

Specifically report:
1. **Project structure** — directory layout, module organization, key entry points
2. **Relevant existing code** — files/modules that will be modified or extended
3. **Patterns and conventions** — how similar features are implemented (naming, file placement, testing patterns, error handling)
4. **Dependencies** — relevant libraries, frameworks, internal packages
5. **Test infrastructure** — how tests are organized, what frameworks are used, how to run them
6. **Build/deploy** — build system, CI/CD pipeline, deployment patterns
7. **Extension points** — plugin APIs, hooks, interfaces, or abstractions the implementation should use
```

If the spec spans multiple repos, spawn one explorer agent per repo in parallel.

### 3. Analyze the Spec for Implementation and Orchestration

Spawn a `planner` agent with the spec content and the explorer's findings:

```
Given this spec and codebase analysis, design repo-local phased implementation plans plus a high-level orchestration plan:

<spec content>
<explorer findings>

For each repo-local phase, identify:
- What is being built/changed
- Which files are created or modified
- Dependencies on other phases
- What "done" looks like (testable criteria)
- Logical groupings of work that a single coding agent could tackle independently

Also identify the high-level orchestration across repos/worktrees:
- Which repo-local phases can run in parallel
- Which repo-local phases must be sequential
- Good review gates between orchestration steps
- Good candidate points to create local git commits for tracking/review purposes
- Commit checkpoints must explicitly say to commit but NOT push
```

### 4. Synthesize the Repo-Local Implementation Plan(s)

Using the explorer and planner outputs, write the repo-local implementation plan(s). These plan files are designed for consumption by an orchestrating agent that delegates work to coding agents.

If multiple repos or worktrees are in scope, write one `.planning/PLAN.md` per repo/worktree using the repo-specific subset of phases and tasks. Keep cross-repo sequencing out of these repo-local files; that belongs in `IMPL_ORCHESTRATION_PLAN.md`.

Each repo-local plan MUST follow this exact format:

```markdown
# Implementation Plan: <Idea Name>

> <1-2 sentence description of what is being built>

## Metadata
- **Spec:** <link or reference to the spec>
- **Target repo:** <repo URL>
- **Generated:** <today's date>
- **Status:** draft | in-progress | complete

## Architecture Overview

<Brief description of the high-level approach, key architectural decisions, and how this fits into the existing codebase. Reference specific directories, modules, and patterns from the explorer findings.>

## Phases

### Phase 1: <Phase Name>

**Goal:** <What this phase accomplishes>
**Depends on:** <none | Phase N>

#### Tasks

- [ ] **1.1 <Task title>**
  - **Files:** `path/to/file.go`, `path/to/other.go`
  - **Action:** <Create | Modify | Extend | Refactor>
  - **Details:** <Precise description of what to do. Reference existing patterns, interfaces, and conventions by name. Include function signatures, struct definitions, or API shapes where they help clarify scope.>

- [ ] **1.2 <Task title>**
  - **Files:** `path/to/file.go`
  - **Action:** <Create | Modify | Extend | Refactor>
  - **Details:** <...>

#### Definition of Done
- [ ] <Testable criterion 1>
- [ ] <Testable criterion 2>
- [ ] <Tests pass: describe what tests>

---

### Phase 2: <Phase Name>
...

## File Change Map

A consolidated view of every file touched across all phases.

| File | Phase(s) | Action | Summary |
|------|----------|--------|---------|
| `path/to/file.go` | 1, 3 | Modify | <what changes> |
| `path/to/new_file.go` | 2 | Create | <what it is> |

## Testing Strategy

<How to validate the implementation at each phase and overall. Reference the target repo's existing test patterns, frameworks, and commands.>

## Definition of Done (Overall)

- [ ] <High-level completion criterion 1>
- [ ] <High-level completion criterion 2>
- [ ] All tests pass
- [ ] <Any integration/acceptance criteria from the spec>
```

### 5. Write the Repo-Local Plan(s) to the Target Repo Worktree(s)

Use the `local_path` from `project.yaml` to locate each target repo. If the idea has active worktrees (in `session.md`), write to the matching worktree path instead — that's the working copy.

```bash
# Use the worktree path if available, otherwise the main checkout
mkdir -p <repo-path>/.planning
```

Write each synthesized repo-local plan to `<repo-path>/.planning/PLAN.md`.

### 6. Write the Orchestration Plan to the Idea Folder

Write a separate, high-level orchestration plan to `<idea-path>/IMPL_ORCHESTRATION_PLAN.md`.

This plan intentionally avoids implementation specifics. It should coordinate execution across the detailed repo-local plan(s), calling out sequencing, parallelism, and review checkpoints.

Use this exact format:

```markdown
# Implementation Orchestration Plan: <Idea Name>

> <1-2 sentence description of how implementation should be coordinated across repos/worktrees>

## Metadata
- **Spec:** <link or reference to the spec>
- **Generated:** <today's date>
- **Status:** draft | in-progress | complete
- **Repos / worktrees in scope:** `<repo-a>`, `<repo-b>`
- **Detailed plans:** `<repo-a>/.planning/PLAN.md`, `<repo-b>/.planning/PLAN.md`

## Repo Phase Summary

| Repo / Worktree | Detailed Plan | Relevant Phases | Notes |
|-----------------|---------------|-----------------|-------|
| `<repo-a>` | `.planning/PLAN.md` | 1, 2, 4 | <brief summary> |
| `<repo-b>` | `.planning/PLAN.md` | 1, 3 | <brief summary> |

## Execution Steps

### Step 1: <Step Name>
- **Complete first:** `<repo-a>` Phase 1
- **Can run in parallel:** `<repo-b>` Phase 1, `<repo-c>` Phase 1
- **Why this ordering:** <dependency or risk rationale>
- **Review gate:** <what to review/confirm before continuing>
- **Commit checkpoint:** Create local git commit(s) for the completed repo phase(s) to preserve progress and simplify review. Do not push.

### Step 2: <Step Name>
- **Complete first:** <repo/phase list>
- **Can run in parallel:** <repo/phase list or none>
- **Why this ordering:** <dependency or risk rationale>
- **Review gate:** <what to review/confirm before continuing>
- **Commit checkpoint:** Create local git commit(s) for the completed repo phase(s). Do not push.

## Suggested Review Rhythm

- Review the repo-local `PLAN.md` output for each completed orchestration step before starting dependent work.
- Use commit checkpoints to create clean handoff/review boundaries without pushing unfinished work.
- Reconcile parallel workstreams at each review gate before moving on to the next sequential step.

## Completion Criteria

- [ ] All repo-local phases listed in this plan are complete
- [ ] Sequential dependencies were respected
- [ ] Parallel workstreams were reconciled at each review gate
- [ ] Local commit checkpoints were created for each major orchestration step
```

Present both the repo-local plan(s) and `IMPL_ORCHESTRATION_PLAN.md` to the user for review before finalizing.

### 7. Handle User Feedback

The user may want to adjust either the repo-local plans or the orchestration plan before finalizing. Common requests:
- **Reorder phases** — adjust dependencies and task numbering
- **Split or merge phases** — break down further or consolidate
- **Add/remove tasks** — refine scope
- **Adjust granularity** — more or less detail in task descriptions
- **Change file assignments** — correct which files are involved
- **Change orchestration sequencing** — adjust which repo phases run sequentially vs. in parallel
- **Change commit checkpoints** — move or rename recommended local commit boundaries

Make edits directly to the plan and re-present the changed sections.

### 8. Update Planning Repo

Once the user approves the plan:

1. Update session state:
   ```bash
   python3 bin/planning update-session \
     --project <project-slug> \
     --idea <idea-slug> \
     --phase implementing \
     --summary "Repo-local implementation plan(s) generated in target repo `.planning/PLAN.md` file(s), with cross-repo sequencing captured in `IMPL_ORCHESTRATION_PLAN.md`." \
     --set-next-steps "Execute implementation plan Phase 1" "Review Phase 1 output"
   ```

2. Update registry:
   ```bash
   python3 bin/planning update-registry \
     --project <project-slug> \
     --idea <idea-slug> \
     --field status \
     --value implementing
   ```

### Important Notes

- **The explorer deep-dive is mandatory.** Do not skip it or substitute cached knowledge. The plan's quality depends on grounding in the actual codebase.
- **Tasks should be agent-sized.** Each task should be something a single coding agent can complete in one session — not too large (ambiguous scope) and not too small (trivial one-liners). Aim for tasks that touch 1-3 files with a clear, self-contained objective.
- **Reference real code.** Task details should name actual functions, interfaces, types, and patterns from the target repo. "Implement a handler" is too vague — "Add a `handleCreateAgent` method to `api/handlers.go` following the pattern of `handleCreateBot` on line 142" is actionable.
- **Keep the two plan layers distinct.** Repo-local `PLAN.md` files contain implementation specifics; `IMPL_ORCHESTRATION_PLAN.md` contains only repo phase ordering, parallelization, review gates, and commit checkpoints.
- **Phase ordering matters.** Earlier phases should produce foundations that later phases build on. The orchestration plan should make cross-repo sequencing explicit, while tasks within a repo-local phase may still be parallelized.
- **The file change map is critical.** It lets the orchestrator understand the blast radius and detect conflicts between tasks assigned to different agents.
- **Definition of done must be testable.** "Works correctly" is not a definition of done. "Unit tests pass for the new handler" or "Bot responds to `/slash-command` with the expected JSON payload" is.
- **Commit checkpoints are commit-only.** Recommend points where local work should be committed for tracking and review, but do not instruct the agent to push unless the user explicitly asks.
