# Papers

Published papers by Vincent Randal. All papers on religion have been moved to the wordofgod repository and are published at https://wordofgod.vtrandal.com.

## AI-Assisted Smith Chart Analysis for Antenna Impedance Matching

- [Read online](AI-Assisted-Smith-Chart-Analysis-for-Antenna-Impedance-Matching.html) (best for phones and for listening)
- [Read the PDF](AI-Assisted-Smith-Chart-Analysis-for-Antenna-Impedance-Matching.pdf)
- [LaTeX source](AI-Assisted-Smith-Chart-Analysis-for-Antenna-Impedance-Matching.tex)

The Smith chart remains the standard graphical tool for visualizing complex impedances and designing matching networks for antennas. Large language models and code-generation assistants can compute reflection coefficients, synthesize L-networks, generate Smith-chart plots, and iterate on component values far faster than manual calculation or pure graphical construction. This paper describes the underlying mathematics, the practical steps an AI-assisted workflow follows, the limitations that still require measurement and verification, and the division of labor between the model and the engineer.

## The Erosion and Migration of Moats in the Era of Frontier AI: From Defending Static Infrastructure to Accomplishing High-Value Outcomes

- [Read online](The-Erosion-and-Migration-of-Moats-in-the-Era-of-Frontier-AI.html) (best for phones and for listening)
- [Read the PDF](The-Erosion-and-Migration-of-Moats-in-the-Era-of-Frontier-AI.pdf)
- [LaTeX source](The-Erosion-and-Migration-of-Moats-in-the-Era-of-Frontier-AI.tex)

As frontier AI models absorb execution, middleware and user interfaces, moats built from code, syntax and static workflows are disappearing. This paper describes which barriers are collapsing, where durable defensibility is moving across the value stack (compute and energy scale, proprietary feedback loops, deterministic verification and liability, distribution and physical-world integration), and how builders can work within the resulting barbell economics.

## Capability Uplift Mitigation, Inference-Time Dampening, and the Enterprise Shift to Open-Weights Architectures: An Analysis of Frontier Model Throttling Mechanisms, Bypass Methodologies, and Self-Hosted Deployment Economics in 2026

- [Read online](Capability-Uplift-Mitigation-Inference-Time-Dampening-and-the-Enterprise-Shift-to-Open-Weights-Architectures.html) (best for phones and for listening)
- [Read the PDF](Capability-Uplift-Mitigation-Inference-Time-Dampening-and-the-Enterprise-Shift-to-Open-Weights-Architectures.pdf)
- [LaTeX source](Capability-Uplift-Mitigation-Inference-Time-Dampening-and-the-Enterprise-Shift-to-Open-Weights-Architectures.tex)

This paper describes how commercial AI vendors moved beyond refusing prohibited topics to capping how much technical depth a model volunteers above the level the user shows, the mechanisms used to enforce those caps, why small and medium-sized businesses are moving to self-hosted open-weights and abliterated models, and prompting strategies that work against passive register mirroring in benign technical work.

## The Macro Factory as a Structural Workaround for Capability Uplift Mitigation: Stating Intent at a High Level and Letting Machines Do the Rest

- [Read online](The-Macro-Factory-as-a-Structural-Workaround-for-Capability-Uplift-Mitigation.html) (best for phones and for listening)
- [Read the PDF](The-Macro-Factory-as-a-Structural-Workaround-for-Capability-Uplift-Mitigation.pdf)
- [LaTeX source](The-Macro-Factory-as-a-Structural-Workaround-for-Capability-Uplift-Mitigation.tex)

Commercial AI models answer the question asked and no longer raise the work above the level of the request. This paper shows why the macro factory, a multilevel software factory, works around that: intent is stated at a high level as backlogs of user stories and a prompt pair, a software factory refines a modular design before writing any code, the factory harness makes the software factory better through Create, Operate and Regress, and no agent judges its own work.

## From Moats to the Macro Factory: An Assessment of Three Papers and the Vision They State

- [Read online](From-Moats-to-the-Macro-Factory-An-Assessment-of-Three-Papers-and-the-Vision-They-State.html) (best for phones and for listening)
- [Read the PDF](From-Moats-to-the-Macro-Factory-An-Assessment-of-Three-Papers-and-the-Vision-They-State.pdf)
- [LaTeX source](From-Moats-to-the-Macro-Factory-An-Assessment-of-Three-Papers-and-the-Vision-They-State.tex)

This paper assesses the three papers above and the vision they state. It finds that the three papers state one vision and fit together, that they pull against each other in two places (harnesses and evidence), and that they do not yet demonstrate the vision. It closes the tension about harnesses for the architecture: the factory harness is not the moat, and the durable assets are the backlogs, the prompt pairs and the acceptance criteria. It leaves that tension open for the business: the assets a customer-specific software factory accumulates belong to the customer, so what protects the author's business in customer-specific software factories is not yet decided. It then says what a demonstration requires, including that Pilot #1 is made with an unchanged factory harness and that its cost and the author's decisions are recorded. This version was revised after review by three LLMs.

## Rebuilding the online editions

Each HTML page is generated from its paper's LaTeX source. After editing a paper, run the converter on it, for example:

    python3 tools/tex2html.py The-Erosion-and-Migration-of-Moats-in-the-Era-of-Frontier-AI.tex
