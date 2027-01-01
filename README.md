# Agent Skills Repository

[![skills.sh](https://skills.sh/b/ohmygodashish/skills)](https://skills.sh/ohmygodashish/skills)

Curated AI agent skills for **engineering**, **learning**, **career**, **finance**, and **productivity**. Easily installable across AI coding agents (Cursor, Claude Code, Copilot, Cline, Antigravity, etc.) using `npx skills`.

---

## Quickstart & Installation

Install skills directly into your project using the standard `npx skills` CLI:

### 1. Install All Skills
```bash
npx skills@latest add ohmygodashish/skills --all
```

### 2. Interactive Selection
```bash
npx skills@latest add ohmygodashish/skills
```

### 3. Install a Specific Skill
```bash
npx skills@latest add ohmygodashish/skills --skill=<name>
```

### 4. Update Installed Skills
```bash
npx skills@latest update <name>
```

---

## Plugin Marketplace Installation

Install the full skill collection as a managed plugin.

### Claude Code
Run inside Claude Code:
```text
/plugin install skills --marketplace ohmygodashish/skills
```

### Codex
```bash
codex plugin marketplace add ohmygodashish/skills
codex plugin add skills@ohmygodashish-skills
```

### Antigravity
```bash
agy plugin install https://github.com/ohmygodashish/skills
```

---

## Maintainer & Development Utilities

If you clone or fork this repository to develop/test your own skills locally:

### 1. List All Skills & Descriptions
```bash
./scripts/list-skills.sh
```

### 2. Symlink Skills to Local Agent Directories
```bash
# Preview what would be linked, without touching the filesystem
./scripts/link-skills.sh --dry-run

# Link all skills to global agent folders (~/.claude/skills and ~/.agents/skills)
./scripts/link-skills.sh

# Or link all skills directly into a specific project
./scripts/link-skills.sh /path/to/my-project/.agents/skills
```

The script only ever replaces symlinks. If a destination entry is a real directory, it is reported and skipped rather than deleted. This is common after installing with `npx skills add`, which copies real files into `~/.claude/skills/`; expect a `REFUSING` line per skill in that case. Pass `--force` to replace those directories, which permanently removes them. Run `--dry-run` first if you are unsure what a destination contains.

---

## Available Skills Index

### Engineering
| Skill | Description | Doc | Skill Spec |
| :--- | :--- | :--- | :--- |
| **`create-specification`** | Generate comprehensive technical software specifications and system design docs | [`docs`](./docs/engineering/create-specification.md) | [`SKILL.md`](./skills/engineering/create-specification/SKILL.md) |
| **`handoff`** | Compact current session into structured `.agents/handoff/<theme>-handoff.md` with kickstart prompts | [`docs`](./docs/engineering/handoff.md) | [`SKILL.md`](./skills/engineering/handoff/SKILL.md) |
| **`orchestrator-setup`** | Set up an orchestrator plus subagents workflow for Claude Code, Codex or another harness | [`docs`](./docs/engineering/orchestrator-setup.md) | [`SKILL.md`](./skills/engineering/orchestrator-setup/SKILL.md) |

---

### Learning
| Skill | Description | Doc | Skill Spec |
| :--- | :--- | :--- | :--- |
| **`learning-tutor`** | Adaptive Socratic tutoring: diagnostics, subskill map, linchpin intros, Feynman checks, audits & scenarios | [`docs`](./docs/learning/learning-tutor.md) | [`SKILL.md`](./skills/learning/learning-tutor/SKILL.md) |
| **`learning-planner`** | Fast-track practical competence & day-by-day milestone curriculum | [`docs`](./docs/learning/learning-planner.md) | [`SKILL.md`](./skills/learning/learning-planner/SKILL.md) |
| **`exam-notes-generator`** | Generate targeted study guides and flashcard notes | [`docs`](./docs/learning/exam-notes-generator.md) | [`SKILL.md`](./skills/learning/exam-notes-generator/SKILL.md) |

---

### Career
| Skill | Description | Doc | Skill Spec |
| :--- | :--- | :--- | :--- |
| **`resume`** | ATS diagnosis, recruiter keyword review, XYZ bullet rewrites & mock interviews | [`docs`](./docs/career/resume.md) | [`SKILL.md`](./skills/career/resume/SKILL.md) |

---

### Finance
| Skill | Description | Doc | Skill Spec |
| :--- | :--- | :--- | :--- |
| **`equity-research`** | Two-mode equity research: multi-agent stock screening & shortlists, plus 8-phase fundamental due diligence | [`docs`](./docs/finance/equity-research.md) | [`SKILL.md`](./skills/finance/equity-research/SKILL.md) |
| **`tardis-datasets`** | Discover, stream, cut, and model Tardis daily gzipped CSV market data | [`docs`](./docs/finance/tardis-datasets.md) | [`SKILL.md`](./skills/finance/tardis-datasets/SKILL.md) |

---

### Productivity
| Skill | Description | Doc | Skill Spec |
| :--- | :--- | :--- | :--- |
| **`humanizer`** | Humanize AI writing style to sound natural and engaging | [`docs`](./docs/productivity/humanizer.md) | [`SKILL.md`](./skills/productivity/humanizer/SKILL.md) |
| **`presentation-speaker`** | Format text into engaging spoken presentation style | [`docs`](./docs/productivity/presentation-speaker.md) | [`SKILL.md`](./skills/productivity/presentation-speaker/SKILL.md) |
