---
name: new-idea
description: Add a new idea, milestone, or feature to an existing project. Asks about dependent repos and auto-creates worktrees across them. Use when the user has something new to plan within a project.
---

Add a new idea, milestone, or feature to an existing project. Sets up worktrees across dependent repos so development can begin immediately.

## Instructions

When the user invokes `/new-idea`, follow these steps:

### 1. Select the Project
Read `registry.yaml` to get the list of projects. If there's only one, confirm it. If multiple, use `AskUserQuestion` to let the user pick which project this idea belongs to.

### 2. Gather Idea Information
Use `AskUserQuestion` to collect:
- **Idea name** — Short, descriptive name for this feature/milestone/refactor
- **Initial description** — What's the rough concept? (Can be brief — this will be fleshed out)

### 3. Generate the Slug and Branch Name
Create a URL-safe slug from the idea name (lowercase, hyphens, no special chars). The CLI auto-assigns the next sequential ID (001, 002, etc.).

Generate a branch name in the format: `IDEA-<NNN>-<short-description>`
- The short description should be at most 3 words, derived from the idea name
- Examples: `IDEA-001-agent-sandboxing`, `IDEA-003-tool-filtering`, `IDEA-002-mcp-apps`

### 4. Ask About Dependent Repositories
Read `projects/<project>/project.yaml` to get the project's repo list. Present these repos and ask which ones this idea will touch.

Use `AskUserQuestion`:
```
This project has the following repositories:
<list repos with url and local_path>

Which repos will this idea involve? (Select all that apply, or add others)
Also — are there any additional repos not listed above that this idea depends on?
```

**Infer suggestions** based on the idea description. For example, if the idea mentions "plugin" and the project has a plugin repo, pre-select it.

### 5. Run the CLI to Scaffold the Idea
```bash
python3 bin/planning new-idea \
  --project project-slug \
  --name "Idea Name" \
  --slug idea-slug \
  --description "Initial description to seed the Background section of the spec"
```

### 6. Create Worktrees Across Dependent Repos
Use the CLI to create worktrees in all selected repos with the generated branch name:

```bash
python3 bin/planning create-worktrees \
  --branch IDEA-NNN-short-description \
  --repos "~/workspace/repo1" "~/workspace/repo2" \
  --base main
```

This creates a worktree in each repo on the same branch, so all related changes are coordinated.

### 7. Prompt User to Add Worktree Directories
After worktree creation, the CLI will output the worktree paths. Since `/add-dir` can only be invoked by the user, present clear instructions:

```
Worktrees created! To add them to this session, run:

/add-dir ~/workspace/worktrees/<worktree-path-1>
/add-dir ~/workspace/worktrees/<worktree-path-2>
```

Use the actual paths returned by the `create-worktrees` command.

### 8. Record Dependent Repos in Session
Update the idea's `session.md` to include the dependent repos and branch name under a new `## Worktrees` section:

```markdown
## Worktrees
- **Branch:** IDEA-NNN-short-description
- ~/workspace/worktrees/<worktree-1>
- ~/workspace/worktrees/<worktree-2>
```

This ensures `/continue` can point the user back to the right worktrees.

### 9. Confirm and Offer Next Steps
Tell the user the idea has been created and ask if they want to:
- Start researching (`/research`)
- Jump into spec writing
- Start iterating (`/iterate`)
- Do something else
