---
name: update-repo
description: Iterate on the planning repository itself — add skills, update templates, modify hooks, or refine CLAUDE.md. Use when the user wants to evolve the repo's own infrastructure.
---

Iterate on the planning repository itself — add skills, update templates, modify hooks, refine CLAUDE.md, or evolve the repo structure.

## Instructions

When the user invokes `/update-repo`, follow these steps:

### 1. Understand the Change
Ask the user (or infer from conversation context) what they want to change. Common categories:

- **New skill**: Add a new slash command
- **Update skill**: Modify an existing skill's behavior
- **Template change**: Add or update a scaffolding template
- **Hook change**: Add or modify Claude Code hooks in `.claude/settings.json`
- **Structure change**: Modify the repo's directory conventions or file formats
- **CLAUDE.md update**: Update agent instructions, rules, or workflows
- **AGENTS.md update**: Update universal agent instructions

### 2. Read Current State
Before making changes, read the relevant files to understand what exists:
- For new/updated skills: read `.claude/skills/` directory listing and the relevant `SKILL.md` file(s)
- For template changes: read `templates/` directory listing and the relevant template(s)
- For hook changes: read `.claude/settings.json`
- For structure changes: read `CLAUDE.md` (especially the Repository Structure and File Format Conventions sections)
- For CLAUDE.md/AGENTS.md changes: read the full file

### 3. Propose the Change
Before modifying anything, present the proposed change to the user:
- What file(s) will be created or modified
- A summary of the change
- Any ripple effects (e.g., "adding this skill means we should also update the skills table in CLAUDE.md")

Wait for user approval before proceeding.

### 4. Implement the Change
Make the changes. For each type:

**New skill:**
1. Create `.claude/skills/<skill-name>/SKILL.md` with frontmatter (`name`, `description`) following the pattern of existing skills
2. Add the skill to the Available Skills table in `CLAUDE.md`
3. Update `AGENTS.md` if the skill is relevant to non-Claude agents
4. Update `README.md` skills table

**Updated skill:**
1. Edit the `SKILL.md` file in `.claude/skills/<skill-name>/`
2. Update CLAUDE.md if the skill's purpose or interface changed

**Template change:**
1. Add or edit the template in `templates/`
2. Update CLAUDE.md File Format Conventions if the format changed
3. Update any skills that reference the template

**Hook change:**
1. Edit `.claude/settings.json`
2. Document the hook's purpose in CLAUDE.md if it's significant

**Structure change:**
1. Update CLAUDE.md Repository Structure diagram
2. Update AGENTS.md structure section
3. Update any skills that reference the old structure
4. Update templates if affected

**CLAUDE.md / AGENTS.md update:**
1. Make the edit
2. Ensure consistency between CLAUDE.md and AGENTS.md where they overlap

### 5. Verify Consistency
After making changes, verify that all references are consistent:
- Skills table in CLAUDE.md matches actual files in `.claude/skills/`
- Repository Structure diagram in CLAUDE.md matches actual directory layout
- Templates referenced in skills actually exist in `templates/`
- Hook configuration in `.claude/settings.json` is valid JSON

### 6. Commit the Change
Stage and commit the changes with a clear message describing what was updated and why. Push to the current branch.

### Important Notes
- This is a meta-skill — it modifies the repo's own infrastructure, not project planning documents.
- Always keep CLAUDE.md, AGENTS.md, and README.md in sync when making structural changes.
- When adding a new skill, follow the existing skill format: frontmatter with `name` and `description`, then numbered instruction steps.
- Test hook changes by verifying the JSON is valid before committing.
- If a change is complex or ambiguous, use `AskUserQuestion` to clarify before implementing.
