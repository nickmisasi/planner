# Planning Repository — Agent Instructions (Universal)

This file provides instructions for non-Claude AI agents (Copilot, Cursor, Windsurf, etc.). For Claude Code, see `CLAUDE.md` which has richer, Claude-specific instructions including hooks and skills.

## What This Repository Is

An AI-first planning repository for tracking project ideas, specs, and research. The user interacts exclusively through AI agents — they never read files directly.

## Commands to Run First

```bash
# Always start by reading the master index
cat registry.yaml

# To resume a specific project
cat projects/<project-slug>/project.yaml
cat projects/<project-slug>/context.md

# To resume a specific idea
cat projects/<project-slug>/ideas/<NNN>-<slug>/session.md
cat projects/<project-slug>/ideas/<NNN>-<slug>/spec.md
cat projects/<project-slug>/ideas/<NNN>-<slug>/assumptions.md
# If the idea is implementing or coordinating execution
cat projects/<project-slug>/ideas/<NNN>-<slug>/IMPL_ORCHESTRATION_PLAN.md
```

## Repository Structure

```
planning/
├── CLAUDE.md / AGENTS.md  ← Agent instructions
├── registry.yaml          ← Master index of all projects and ideas
├── projects/
│   └── <project-slug>/
│       ├── project.yaml   ← Project metadata, repo URLs
│       ├── context.md     ← Living architecture/decision notes
│       └── ideas/
│           └── <NNN>-<slug>/
│               ├── spec.md         ← Specification / PRD
│               ├── research.md     ← Research notes
│               ├── session.md      ← Cross-session conversation state
│               ├── assumptions.md  ← Tracked assumptions with confidence scores
│               ├── IMPL_ORCHESTRATION_PLAN.md ← Cross-repo phase sequencing and commit checkpoints
│               └── spikes/         ← Experiment code
└── templates/             ← Templates for scaffolding new projects/ideas
```

## Key Behaviors

### Always Do
- Read `registry.yaml` at the start of every session
- Read `session.md` when resuming work on an idea — it contains full conversation state
- Update `session.md` at the end of every session with progress, decisions, open questions, and next steps
- Update `registry.yaml` when creating or changing the status of projects/ideas
- Use templates from `templates/` when scaffolding new projects or ideas
- Cite sources in `research.md` — include URLs, file paths, commit hashes
- For this planning repo itself, stay on the `main` branch unless the user explicitly asks for a different workflow
- Make small, logical local commits as planning-repo changes develop to preserve iteration history and recovery points

### Never Do
- Create files outside the established directory structure without asking the user
- Assume you know the current state of a project — always read the files first
- Leave `session.md` un-updated at the end of a session
- Put research findings directly in `spec.md` — they belong in `research.md`
- Inflate confidence scores in `assumptions.md` — low scores are useful signals
- Create planning-repo feature branches or repo-local worktrees unless the user explicitly asks for them

## Status Lifecycle

Ideas progress through: `idea` → `researching` → `drafting` → `iterating` → `review` → `ready` → `implementing` → `done`

Ideas can be `abandoned` at any point. Projects can be: `active`, `paused`, or `archived`.

## Working with Target Repos

Projects may reference external repositories in `project.yaml`. Use available tools (gh CLI, git clone, etc.) to access them for research and context gathering. The user has PAT/MCP access configured.

If a milestone closes out work that used implementation worktrees, archive each repo-local `.planning/PLAN.md` into `.planning/milestone-<N>-<slug>/PLAN.md` and create a final local commit if changes remain. Do not push unless the user explicitly asks.

## session.md Format (Critical for Handoff)

```markdown
# Session State: <Idea Name>

## Current Phase
<researching | drafting | iterating | review | ready>

## Last Updated
<date>

## Summary of Progress
<What has been accomplished>

## Key Decisions Made
- <Decision 1>

## Open Questions
- [ ] <Question 1>

## Next Steps
1. <Next thing to do>
```
