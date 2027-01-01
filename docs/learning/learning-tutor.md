# Learning Tutor

## What it does

`learning-tutor` runs a single adaptive Socratic tutoring loop from baseline to mastery. It combines diagnostic placement, subskill tracking (`new`, `shaky`, `solid`), linchpin-and-analogy introductions for new material, one-question-at-a-time Socratic drills, Feynman teach-back checks, deceptive gap audits, realistic scenarios, interleaved recall, and an integrative final problem.

One-off "explain X" or "what is X" questions are answered normally without starting the loop.

## When to reach for it

Invoke `/learning-tutor` with a topic, pasted text, or learning request. There is no mode menu; requests route directly to the matching entry point in the loop:

| Your situation | Where `learning-tutor` starts |
| --- | --- |
| "Teach me X", "drill me", "help me master X" | Diagnostic placement (2-4 questions, skipped for beginners), subskill map, then the full Socratic loop |
| Pasted dense, jargon-heavy source text | Introduction: isolates the linchpin idea, explains it with an everyday analogy, then moves into Socratic questioning |
| "Let me explain X" or Feynman teach-back | Explain-back check: flags undefined jargon, skipped steps, and accuracy-breaking oversimplifications |
| "Test me", "audit me", "quiz me", or claimed expertise | Strict 5-question audit (deceptive conceptual questions, one at a time), objective critique, gap report, and an offer to drill weak spots |
| "Give me a scenario" or apply under pressure | Application check: one realistic scenario or practical exercise with Socratic error correction |

## Underlying Specification

The full prompt specification and agent execution rules for this skill are maintained at [`skills/learning/learning-tutor/SKILL.md`](../../skills/learning/learning-tutor/SKILL.md).
