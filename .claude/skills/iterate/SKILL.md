---
name: iterate
description: Enter the structured iteration/refinement loop for a spec. Extracts assumptions, scores confidence, and drives specs from draft to ready. Use when the user wants to refine and validate a spec.
---

Enter the structured iteration/refinement loop for an idea's spec. This is the core planning workflow that drives specs from draft to ready-for-implementation.

## Instructions

When the user invokes `/iterate`, follow these steps:

### 1. Ensure Context is Loaded
If you haven't already loaded the current idea's files, read them now:
- `spec.md`
- `assumptions.md`
- `research.md`
- `session.md`
- `MILESTONES.md` (if it exists — provides context from prior milestones that may inform assumptions)

If no idea is currently active, trigger the `/continue` skill first to select one.

### 2. Extract Assumptions
Read through `spec.md` carefully and identify every assumption being made. Assumptions include:
- Technical assumptions (e.g., "the API supports pagination")
- User behavior assumptions (e.g., "users will authenticate via SSO")
- Architectural assumptions (e.g., "this can be a plugin, not a core change")
- Scope assumptions (e.g., "we only need to support PostgreSQL")
- Dependency assumptions (e.g., "the upstream library supports Go 1.21")
- Performance assumptions (e.g., "this query will return in <100ms")
- Integration assumptions (e.g., "the webhook payload includes user ID")

### 3. Score and Present
For each assumption, assign an honest confidence score from 1-10:
- **1-3**: We're guessing. This needs validation before proceeding.
- **4-6**: Reasonable assumption but unverified. Should be confirmed.
- **7-8**: Well-supported by research or experience. Minor risk.
- **9-10**: Verified fact or trivially true.

Present to the user:
```
## Spec Summary
<2-3 sentence summary of the spec>

## Phases
<List each phase/milestone from the spec with a brief description>

## Assumptions & Confidence

Overall Confidence: X/10

| # | Assumption | Confidence | Notes |
|---|-----------|------------|-------|
| 1 | ... | X/10 | ... |
| 2 | ... | X/10 | ... |

### Highest Risk (Lowest Confidence)
- Assumption #N (X/10): <why this is risky>
- Assumption #M (X/10): <why this is risky>

### Recommended Next Actions
1. <what would raise confidence the most>
2. <next best action>
```

### 4. Update assumptions.md
Write the full assumptions table and scores to `assumptions.md`. Include an iteration log entry with the date and what changed.

### 5. User Addresses Assumptions
The user will now work to address assumptions. They may:
- **Provide information**: "Actually, I know the API supports X because..."
  -> Update the assumption's confidence and notes
- **Make a decision**: "Let's go with PostgreSQL only"
  -> Update the assumption to addressed, update the spec
- **Request a spike**: "Let's test that API assumption"
  -> Trigger the `/spike` skill
- **Ask for research**: "Can you look into whether the library supports..."
  -> Trigger the `/research` skill
- **Defer**: "Let's flag that for later"
  -> Keep the assumption open but note it's deferred

### 6. Re-score and Repeat
After the user addresses one or more assumptions:
1. Update `assumptions.md` with new scores and statuses
2. Update `spec.md` if any decisions were made that affect the spec
3. Re-present the updated assumptions table with new scores
4. Highlight what changed since last iteration
5. Give a new overall confidence score

### 7. Completion
The iteration loop continues until the user is satisfied. When they indicate they're done:
1. Update `assumptions.md` with final scores
2. Use the CLI to update session and registry:
   ```bash
   python3 bin/planning update-session \
     --project <project-slug> \
     --idea <idea-slug> \
     --phase <iterating|review|ready> \
     --summary "<summary of iteration progress>" \
     --set-next-steps "<next step 1>" "<next step 2>"
   ```
   ```bash
   python3 bin/planning update-registry \
     --project <project-slug> \
     --idea <idea-slug> \
     --field status \
     --value <new-status>
   ```
   - If overall confidence >= 8: suggest moving to `ready`
   - If overall confidence 5-7: suggest `review` status
   - Otherwise: keep at `iterating`
3. Ask if they want to `/export` the spec

### Important Notes
- Be honest with scores. A low score is MORE useful than a falsely high one.
- The overall confidence score is NOT an average — it's weighted by the importance and risk of each assumption.
- If a single critical assumption has a score of 2, the overall confidence should be low regardless of other scores.
- When updating the spec based on decisions, make clean edits. Don't leave old assumptions in the spec text.
