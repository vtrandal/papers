# Grok comments on the ChatGPT and Gemini reviews

Grok · December 29, 2026

## ChatGPT findings

**Finding 1 (Pilot #1 is the first test of harness reuse; the demonstration must use the harness that passed the exit test, unchanged, to produce the minimal factory from the second prompt pair).**
Right.
Deciding passage (Rationale, eight steps, item 5):
“So Create accepts a prompt pair. That keeps my part at a high level of rationale. A better prompt pair gives a better software factory, and the factory harness stays the same.”

Section 7.2 of the assessment only requires that Pilot #1 be made by a minimal software factory from a (not-yet-written) prompt pair. It does not require that the factory harness produced and validated by the exit test be reused without change. The core claim that the harness stays the same is therefore untested by the proposed demonstration.

**Finding 2 (Catalog growth alone establishes no competitive barrier; credit the catalog for verification and attribute proprietary advantage to customer knowledge it captures).**
Right.
The assessment (Section 6.3 table) matches the product catalog to the moats paper’s “System of record and proprietary feedback loops.”
Rationale treats the catalog as the mechanism by which the software factory improves and is held to prior products: “the product catalog grows, and Regress holds the software factory to all of it.”
The moats paper’s proprietary feedback loops are live, closed-loop operational data from real users. A catalog grown only from the author’s own examples supplies regression coverage; it does not yet constitute the proprietary operational context the moats paper says hardens. The assessment over-attributes competitive defensibility to catalog growth by itself.

## Gemini (Antigravity) findings

**Finding 1 (Section 6.3 mistakes customer assets for AI Workload Now’s moat in Line 4).**
Right.
Assessment (Section 6.3):
“This answers the question of what a customer buys. A customer who buys a customer-specific software factory is not buying code that cannot be copied. The customer is buying backlogs that state the customer’s intent precisely, a product catalog that records everything the customer’s software factory has been proven to build, and acceptance criteria that keep that proof honest. Those assets grow with use, and a competitor cannot regenerate them from a model.”

Rationale:
“A customer-specific software factory together with its factory harness is what the macro factory produces, and what the fourth line of the business delivers.”
and
“It’s the bootstrap layer and the factory harness that give me hope that I can create custom factories that offer high value to my customers.”

The assets named in Section 6.3 accumulate on the customer’s side after delivery and protect the customer. They do not constitute a durable vendor moat that protects AI Workload Now’s margins. The assessment correctly answers what the customer is buying that is not merely regenerable code, but it does not close the moat tension for the vendor in Line 4. Rationale locates the value AI Workload Now delivers in the ability to produce the custom multilevel factory (factory + harness), not in the customer’s subsequent catalog.

**Finding 2 (Section 7.2 lacks a cost/effort gate and an unchanged-harness check for Pilot #1).**
Right.
Same deciding passage as ChatGPT Finding 1:
“A better prompt pair gives a better software factory, and the factory harness stays the same.”

Section 7.2 notes that a measure of the author’s decisions per user story has been proposed but not settled, and that the prompt pair for Pilot #1 does not yet exist. It does not require, as a pass condition, that the factory harness remain unchanged from the trivial prompt pair, nor that token cost, runtime, or human decisions stay below a pre-set threshold. Without those checks, a video could be produced by harness edits or by heavy manual steering and still be counted as a demonstration of the vision stated in Rationale.
