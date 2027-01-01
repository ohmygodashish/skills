# Resume

## What it does

`resume` is a career resume and interview coach with four modes: diagnose a resume the way a real applicant tracking system (ATS) would, act as a senior recruiter for keyword research and missing-skills analysis, rewrite every experience bullet with Google's XYZ formula, and run a realistic hiring-manager mock interview with scoring and a study plan. Use it when the user asks to diagnose, audit, scan, or fix their resume, asks why they aren't getting interviews, wants keyword or recruiter review, wants stronger bullets, or wants interview prep.

## When to reach for it

You invoke this by typing `/resume`.

The four modes run in an ideal order: **diagnose** (fix ATS blockers first), **keywords** (align with market keywords), **rewrite** (strengthen bullets using those keywords), then **interview** (prepare for the real interview). A request that clearly maps to one mode goes straight to it. A bare `/resume` or open-ended request lists the four modes and asks whether to run the full sequence (recommended) or only selected modes, then waits for the answer.

| Your situation | What `resume` gives back |
| --- | --- |
| Resume getting auto-rejected by ATS software | Diagnose mode: ATS-killer scan, section-by-section audit, missing signals, and top 5 ranked impact fixes |
| Unsure which keywords recruiters and job listings expect | Keywords mode: top 15 keywords ranked by frequency, missing and buried keywords, 2026 trending skills, buzzwords to cut, and a ranked 5-change action list |
| Bullet points lack metrics or impact | Rewrite mode: every experience bullet rewritten with Google's XYZ formula, before-and-after for the 5 highest-impact bullets, and why each is stronger |
| Preparing for an interview and wanting honest feedback | Interview mode: 30-minute mock interview (5 technical, 3 STAR behavioural), per-answer scoring out of 10, hireability score out of 100, weakest answers, and a study plan |

## Interactive output

On request only. The skill never offers this and never writes anything by default, because resume text is personal data that stays in the conversation. Ask for an interactive or HTML version and you get one self-contained HTML file for the mode: a diagnosis page with the ATS-killer list, section findings, missing signals, top 5 fixes checklist, and before-and-after toggle; a keyword analysis page with a filterable keyword table, trending-skills panel, buzzwords to cut, and action checklist; a bullet rewrites page with before-and-after pairs, copy buttons, and unverified-number warnings; or, after the interview only, a debrief page with the hireability score, paraphrased weakest answers, questions to rehearse, and study plan. Every page carries no name, address, phone number, or email, quotes only the lines being flagged, and never reproduces the full resume or transcript.

## Underlying Specification

The full prompt specification and agent execution rules for this skill are maintained at [`skills/career/resume/SKILL.md`](../../skills/career/resume/SKILL.md).
