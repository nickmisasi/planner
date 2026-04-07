---
name: status
description: Display a dashboard of all projects and their ideas with status, confidence scores, and staleness detection. Use when the user wants an overview of planning progress.
---

Display a dashboard of all projects and their ideas.

## Instructions

When the user invokes `/status`, follow these steps:

### 1. Run the CLI
Use the `planning` CLI to get the full dashboard (includes confidence scores from assumptions.md and stale item detection):

```bash
python3 bin/planning status
```

### 2. Present the Output
Show the CLI output to the user. The dashboard includes:
- All projects grouped by status (active/paused/archived)
- Each idea with its status, last session date, and confidence score
- Summary counts (total projects, ideas, ready, stale)

### 3. Offer Actions
After presenting the dashboard, ask if the user wants to:
- Continue work on a specific idea (`/continue`)
- Create a new project (`/new-project`)
- Add a new idea to an existing project (`/new-idea`)
- Archive or change status of any items
