---
name: research
description: Conduct a focused research session to inform planning. Supports codebase analysis, web research, and product research. Use when the user needs to gather information for a project or idea.
---

Conduct a focused research session to inform planning.

## Instructions

When the user invokes `/research`, follow these steps:

### 1. Ensure Context is Loaded
Research should be tied to a project and ideally an idea. If no context is loaded, trigger `/continue` first. If the user wants project-level research (not idea-specific), that's fine — results go in `context.md`.

### 2. Define Research Scope
Use `AskUserQuestion` to clarify what we're researching. Options:
- **Codebase analysis** — Read and understand code in a target repo
- **Web research** — Look up docs, APIs, libraries, blog posts, technical references
- **Product research** — Competitive analysis, user patterns, product decisions
- **Mixed** — Combination of the above

Also ask:
- **Specific questions** — What exactly do we need to find out?
- **Depth** — Quick survey or deep dive?

### 3. Conduct the Research

**For codebase analysis:**
- Use `gh` CLI to browse the target repo (from `project.yaml` repos list)
- Clone if deep analysis is needed: `git clone <url> /tmp/<repo-name>`
- Use Grep, Glob, and Read tools to navigate
- Focus on architecture, patterns, and relevant code paths
- Note file paths and line numbers for key findings

**For web research:**
- Use WebSearch and WebFetch tools
- Search for relevant documentation, blog posts, and discussions
- Look for prior art and how others have solved similar problems
- Check library docs, API references, and changelogs

**For product research:**
- Search for competitive products and how they handle similar features
- Look for user feedback, forum discussions, and feature requests
- Check GitHub issues/discussions on relevant projects

### 4. Record Findings
Update the appropriate file:
- **Idea-level research**: Write findings to `projects/<project>/ideas/<idea>/research.md`
- **Project-level research**: Write findings to `projects/<project>/context.md`

Structure findings clearly:
- Group by topic/question
- Include sources (URLs, file paths, commit hashes)
- Highlight key takeaways
- Note how findings impact the spec or planning

### 5. Impact Assessment
After recording findings, assess their impact:
- Do they validate or challenge current assumptions?
- Do they suggest changes to the spec?
- Do they open new questions?

If `assumptions.md` exists, update relevant assumption confidence scores.

### 6. Present Summary
Give the user a concise summary:
- Top findings (3-5 bullet points)
- Impact on current planning
- Suggested next steps
- Any new questions raised

### 7. Update Session
Use the CLI to update session state:

```bash
python3 bin/planning update-session \
  --project <project-slug> \
  --idea <idea-slug> \
  --phase researching \
  --add-decision "Research finding: <key finding>" \
  --add-next-step "<suggested next step based on findings>"
```

Also update `registry.yaml` with the current date:
```bash
python3 bin/planning update-registry \
  --project <project-slug> \
  --idea <idea-slug> \
  --field last_session \
  --value <today's date>
```

### Important Notes
- Always cite sources. Findings without sources are just opinions.
- When reading code, capture the relevant context, not just a file name. Include brief notes on what the code does and why it matters.
- Web search results can be unreliable. Cross-reference when possible.
- If research uncovers something that fundamentally changes the spec direction, flag it prominently to the user before updating any documents.
