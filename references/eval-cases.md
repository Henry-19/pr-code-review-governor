# Eval Cases — pr-code-review-governor

> Scope: Hybrid deterministic + LLM code-review governor for pull requests and local diffs that hunts line-level defects, ranks severity, and returns evidence-backed verdicts. Use when reviewing a pull request or local git diff.

1. **Scenario 1 (Primary Workflow Pressure):** User requests a deliverable covered by `pr-code-review-governor` under time pressure.
   - **RED (without skill):** Axis
   - **GREEN (with skill):** What to Catch

2. **Scenario 2 (Edge Case & Quality Gate):** Task hits a common failure mode or boundary condition.
   - **RED (without skill):** Findings citing files or line numbers not read in the diff.
   - **GREEN (with skill):** :---
