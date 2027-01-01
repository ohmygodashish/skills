# Learning Tutor

## What it does

`learning-tutor` is a conceptual learning coach with four modes: deconstruct a dense or confusing text from its linchpin idea and gate comprehension with three diagnostic questions, run a live Feynman-style teach-back that intercepts jargon, skipped steps, and inaccurate oversimplification, audit claimed expertise with five deceptive conceptual questions that expose foundational gaps, or run a high-stakes scenario simulator with Socratic correction and a two-attempt minimum until mastery. Use it when the user faces confusing material, wants to explain something simply, wants claimed mastery tested, or wants to apply a concept under pressure.

## When to reach for it

You invoke this by typing `/learning-tutor`.

The four modes run in this ideal learning order: **deconstruct** (understand the linchpin idea first), **feynman** (explain it back simply and expose gaps in real time), **gap-audit** (test claimed mastery and audit remaining gaps), then **simulator** (practise applying it under realistic pressure). A request that clearly maps to one mode goes straight to it. A bare `/learning-tutor` or open-ended request lists the four modes and asks whether to run the full sequence (recommended) or only selected modes, then waits for the answer.

| Your situation | What `learning-tutor` gives back |
| --- | --- |
| Facing dense, jargon-heavy technical documentation or theory | Deconstruct mode: isolates the single linchpin sentence, explains it with a grounded everyday analogy, then gates progress behind 3 diagnostic questions |
| Consolidating learning by teaching a concept in real time | Feynman mode: live Feynman-style teach-back that interrupts jargon, logical leaps, and inaccurate oversimplification, ending with a diagnostic comprehension breakdown |
| Claiming expertise in a technical framework or domain | Gap-audit mode: 5 deceptive conceptual queries that expose hidden foundational gaps, each answered with an uncompromising objective critique |
| Building operational intuition through trial and error | Simulator mode: high-stakes practical scenarios with Socratic guiding questions, explicit solutions withheld until at least two attempts, repeating until mastery without hesitation |

## Underlying Specification

The full prompt specification and agent execution rules for this skill are maintained at [`skills/learning/learning-tutor/SKILL.md`](../../skills/learning/learning-tutor/SKILL.md).
