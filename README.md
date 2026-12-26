# Helpy Skills

Open-source **Agent Skills** for building effective, humane interactive self-help and learning programs — compatible with **Claude Code**, **Cursor**, **Antigravity**, and any agent that reads `SKILL.md`.

## Included Skill

### `interactive-program-design`

A practical two-stage workflow for designing interactive behavioral, CBT, and skill-building lessons that people actually finish and apply in daily life.

It guards against four common failures:
1. **Dry textbook walls** — paragraphs of theory with no lived experience.
2. **Filler mini-games** — playful clicks that never transfer outside the app.
3. **Quiz fatigue** — repeating the exact same "Scenario 1 of 4" format in consecutive lessons.
4. **Vague reassurance** — empty slogans instead of explaining real psychological and physiological mechanisms.

#### Built on three established frameworks
- **BIT Model adaptation** — adapted from David C. Mohr et al. (2014), *The Behavioral Intervention Technology Model*, *JMIR* (maps the original 5 components into a practical 4-part pre-build Lesson Passport).
- **Action Mapping** — Cathy Moore's single-question filter for cutting every screen that does not support a real-world action.
- **Puzzle-First + Merrill's First Principles** — a 5–6 screen lesson arc (lived paradox → real mechanism → one dedicated interactive mechanic → personal transfer → experience-based recap → concrete practice) paired with a **No-Repeat Mechanics Registry**.

#### Two-stage pipeline
1. **Stage 1 — 1-Page Lesson Spec (Markdown, before any code or art):** passport, registry check, verbatim copy for every screen, and pre-ship audit.
2. **Stage 2 — Build & Mobile QA:** only after the spec is approved.

## Repository Layout

```text
helpy-skills/
├── LICENSE
├── README.md
└── skills/
    └── interactive-program-design/
        ├── SKILL.md                           # Primary Agent Skill (English)
        ├── SKILL.ru.md                        # Russian companion version
        └── references/
            ├── lesson-spec-template.md        # Stage 1 Markdown template
            └── mechanics-catalog.md           # 8 reusable interaction patterns
```

## Installation

### Option 1: Install with `skills` CLI
```bash
npx skills add sibmihail/helpy-skills
```

### Option 2: Copy directly into your agent's skills folder
- **Claude Code:** copy `skills/interactive-program-design/` to `.claude/skills/interactive-program-design/`
- **Cursor:** copy `skills/interactive-program-design/` to `.cursor/skills/interactive-program-design/`
- **Antigravity:** copy `skills/interactive-program-design/` to `~/.gemini/config/skills/interactive-program-design/`

Then ask your agent, for example:
> *"Use `interactive-program-design` to write a Stage 1 1-page lesson spec for a lesson on breaking late-night rumination loops."*

## Attribution

Created and open-sourced by the team building [Helpy](https://cbtwithai.com) — CBT, ACT & DBT self-help across iOS, Android, macOS, Apple Watch, and Web.

Licensed under the [MIT License](LICENSE).
