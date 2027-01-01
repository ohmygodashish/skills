# Learning Planner

## What it does

`learning-planner` is a learning path designer with two modes: quick-start builds fast practical competence under a tight timeline by naming the first practical step, cutting non-essential subtopics, and giving one high-impact exercise, while full plan builds a day-by-day personalized curriculum converging on a specific milestone with a binary completion criterion and a do-not-do guardrail per day. Use it when the user has a deadline to become functional in a skill, wants to know where to start with limited time, or wants a day-by-day plan, curriculum, schedule, or learning roadmap.

## When to reach for it

You invoke this by typing `/learning-planner`.

The two modes run in this order: **quick-start** (fast practical competence under a tight timeline), then **plan** (day-by-day curriculum converging on a milestone). A request that clearly maps to one mode goes straight to it. A bare `/learning-planner` or open-ended request lists both modes and asks whether to run one or both, then waits for the answer. A request that clearly needs both runs full plan.

| Your situation | What `learning-planner` gives back |
| --- | --- |
| Tight deadline to become functional in a new skill | Quick-start mode: targeted first practical step, explicit list of subtopics and theory to ignore, and one high-leverage exercise |
| Avoiding time-wasting sub-topics under limited time | Quick-start mode: focused practical execution plan with no abstract theory bloat or generic syllabus |
| Need to master a skill outcome within specific time constraints | Full plan mode: day-by-day personalized learning path with one task per day and a binary completion criterion |
| Keeping a long plan on track against target outcomes | Full plan mode: explicit do-not-do guardrail per day, iteratively refined until the path converges on the milestone |

## Interactive output

Full plan mode only. Once the curriculum is written, the skill offers, on a single line, to build it as an interactive plan. Decline and nothing is written. Accept and you get one self-contained HTML file in the working directory with a card per day showing the task, its completion criterion, and its guardrail, plus checkboxes whose state persists across reloads and a progress bar against the milestone. The file has no dependencies and works offline.

## Underlying Specification

The full prompt specification and agent execution rules for this skill are maintained at [`skills/learning/learning-planner/SKILL.md`](../../skills/learning/learning-planner/SKILL.md).
