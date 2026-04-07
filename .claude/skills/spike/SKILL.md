---
name: spike
description: Set up and run a focused experiment to validate an assumption or test a theory. Use when the user needs to verify something hands-on before committing to an approach.
---

Set up and run a focused experiment to validate an assumption or test a theory.

## Instructions

When the user invokes `/spike`, follow these steps:

### 1. Ensure Context is Loaded
The spike should be related to a current idea. If no idea is active, trigger `/continue` first.

### 2. Define the Spike
Use `AskUserQuestion` to clarify:
- **Question to answer** — What specific assumption or theory are we testing?
- **Approach** — How will we test it? (API call, prototype code, config test, etc.)
- **Success criteria** — What result would validate or invalidate the assumption?
- **Time box** — How much effort is appropriate? (quick test, small prototype, deeper investigation)

### 3. Scaffold the Spike
Use the `planning` CLI to create the spike directory and README:

```bash
python3 bin/planning new-spike \
  --project <project-slug> \
  --idea <idea-slug> \
  --name "Spike Name" \
  --slug spike-slug \
  --question "What are we trying to find out?" \
  --approach "How we will test it" \
  --criteria "What result we are looking for"
```

### 4. Run the Spike
Execute the experiment. This may involve:
- Writing small test scripts or prototype code in the spike directory
- Making API calls to test endpoint behavior
- Cloning a target repo and reading/testing code
- Testing configurations or library behavior
- Any other hands-on investigation

Keep the code minimal and focused. This is a throwaway experiment, not production code.

### 5. Record Results
Update the spike's `README.md` Results and Conclusion sections with:
- What happened? What did we observe?
- Does this validate or invalidate the assumption?
- Include any relevant output, error messages, or data

### 6. Update Planning Documents
1. **assumptions.md**: Update the relevant assumption's confidence score and notes based on spike results
2. **research.md**: Add a brief summary of the spike and its findings under a new section
3. **session.md**: Use the CLI to record the spike:
   ```bash
   python3 bin/planning update-session \
     --project <project-slug> \
     --idea <idea-slug> \
     --add-decision "Spike confirmed: <finding>" \
     --add-next-step "<what to do next based on results>"
   ```

### 7. Report Back
Present the spike results to the user:
- What we tested
- What we found
- How it affects the spec (new confidence score for the assumption)
- Recommended next steps

### Important Notes
- Spikes are experiments, not implementations. Keep them small.
- Always record results, even negative ones. "This doesn't work" is valuable information.
- Clean up any temporary resources (cloned repos, running processes) after the spike.
- If a spike requires access to a private repo, use `gh` CLI or `git clone` with the user's configured auth.
