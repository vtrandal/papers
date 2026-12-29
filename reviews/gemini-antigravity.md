# Review of *From Moats to the Macro Factory* — Gemini (Antigravity)

Branch: `assessment-of-three-papers` (`vtrandal/papers`)  
Checked against: the three published papers on `main` and `docs/rationale/rationale.tex` on `main` of `vtrandal/pipeline`  
Date: December 29, 2026

## Answers

1. **Do the three papers state one vision and fit together, as Sections 2 to 4 say?**  
   Yes. Read in sequence, they form a coherent argument—where value moves (moats), what a builder cannot rely on from commercial models (capability uplift), and how one person builds anyway (macro factory)—and Section 4.4 accurately resolves the frontier-versus-open-weights split via per-agent model configuration.

2. **Are the two tensions in Section 5 real, and does Section 6 close the tension about harnesses?**  
   Both tensions in Section 5 are real. Section 6 closes the architectural tension (a factory harness is a generated build-and-test gate, not a defended agentic runtime), **but Section 6.3 is wrong about Line 4's moat**: it treats the customer's backlogs, product catalog, and acceptance criteria as the business moat, when under the moats paper's own definition those customer-owned assets accumulate after purchase and protect the customer rather than AI Workload Now.

3. **Is anything missing from Section 7 that a demonstration requires?**  
   Yes: Section 7.2 gives Pilot #1 no falsifiable gate for cost and human effort, and does not require verifying that the factory harness stays unchanged when moving from the trivial prompt pair to the minimal prompt pair. Without both checks, Pilot #1 can produce a video by brute force—repeating the October Ring factory's failure of converging at unsustainable cost—and look like a successful demonstration.

## Findings

1. **Section 6.3 mistakes customer assets for AI Workload Now's moat in Line 4.**  
   - *What is wrong:* After Section 6.2 concedes that factory harness and software factory code are cheap and regenerable, Section 6.3 claims the moat tension is closed because a customer buys precise backlogs, a growing product catalog, and acceptance criteria that a competitor cannot regenerate from a model. That does not match *Rationale* (which says AI Workload Now delivers a custom multilevel factory and sells from its own worked backlogs), misclassifies a regression catalog as a live operational system of record, and confuses post-delivery *customer* assets with a *vendor* moat that protects AI Workload Now's margins.  
   - *Why it would change a decision:* Treating Line 4's moat as already closed could lead you to sell one-off factory handoffs that leave AI Workload Now with no durable advantage instead of structuring Line 4 around ongoing operation, verification, or proprietary cross-customer prompt pairs and worked backlogs.  
   - *Fix:* Revise Section 6.3 to separate the customer's compounding assets from AI Workload Now's vendor moat, stating plainly that delivering a standalone factory leaves the Line 4 vendor moat open unless you retain the ongoing operational/verification loop or rely on your own accumulated prompt pairs and worked backlogs.

2. **Section 7.2 lacks a cost/effort gate and an unchanged-harness check for Pilot #1.**  
   - *What is wrong:* Section 7.1 sets a strict, falsifiable exit test for plumbing, but Section 7.2 treats producing Pilot #1 with the minimal software factory as demonstrating the vision without requiring that the factory harness remain unchanged from the trivial prompt pair (flagged as unproven in *Rationale*) or bounding token cost and human intervention (the exact reason the October Ring factory was set aside and a friction named in the moats paper).  
   - *Why it would change a decision:* A Pilot #1 that ships only after heavy manual steering, excessive token spend, or hand-edits to the factory harness would falsely validate the architecture and push you into sensor fusion or customer factories on an unviable cost or reuse model.  
   - *Fix:* Add two explicit pass conditions to Section 7.2: the factory harness must produce the minimal software factory from the new prompt pair without harness code changes, and Pilot #1 must record total token cost, runtime, and human decisions per user story against a threshold set before the run.

## Verdict

**No** — Sections 2 to 5 and the architectural half of Section 6 hold, but Section 6.3 fails to close the moat tension for customer-specific software factories because the compounding assets it names belong to the customer rather than giving AI Workload Now a durable vendor moat.
