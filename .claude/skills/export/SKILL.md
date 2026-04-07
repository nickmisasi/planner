---
name: export
description: Produce a clean, shareable spec document from the current idea's spec. Use when the user is ready to share a spec with others.
---

Produce a clean, shareable spec document from the current idea's spec.

## Instructions

When the user invokes `/export`, follow these steps:

### 1. Ensure Context is Loaded
Read the current idea's `spec.md`, `research.md`, and `assumptions.md`. If no idea is active, trigger `/continue` first.

### 2. Generate the Export
Create a clean, self-contained Markdown document. The output should:

**Header:**
```markdown
# <Idea Name>
**Author:** Nick Misasi
**Date:** <today's date>
**Status:** <current status>
**Project:** <project name>
```

**Sections (in order):**
1. **Background** — Context the reader needs. Pull from spec.md Background section.
2. **Problem Statement** — What we're solving. From spec.md.
3. **Proposal** — High-level solution. From spec.md.
4. **Technical Details** — Architecture, APIs, data models. From spec.md. Inline any critical research findings from research.md that support the technical choices.
5. **Milestones** — Phases and task breakdowns. From spec.md.
6. **Open Questions** — Remaining unknowns. From spec.md open questions + any unresolved assumptions from assumptions.md with confidence < 7.
7. **Out of Scope** — What we're not doing. From spec.md.
8. **References** — Links to relevant docs, repos, prior art. Compiled from spec.md and research.md.

**Formatting rules:**
- No internal repo references (no paths like `projects/foo/ideas/...`)
- No assumption confidence scores (those are internal)
- Professional tone, suitable for a Mattermost channel post
- Use clear headers and bullet points
- Include diagrams or code blocks where the spec has them
- Keep it concise — a spec, not a novel

### 3. Present the Export
Output the full generated document as a code block so the user can review it.

### 4. Ask About Delivery
Use `AskUserQuestion` to ask:
- **Copy to clipboard** — Just show it (already done above)
- **Save to file** — Write to `projects/<project>/ideas/<idea>/export.md`
- **Both**

### 5. Update Session
Use the CLI to note the export:
```bash
python3 bin/planning update-session \
  --project <project-slug> \
  --idea <idea-slug> \
  --add-decision "Exported spec on <today's date>"
```
