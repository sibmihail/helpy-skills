---
name: interactive-program-design
description: Design effective interactive behavioral, CBT, and skill-building lessons using a BIT Model adaptation (Mohr et al., 2014), Action Mapping (Cathy Moore), a Brilliant-style puzzle-first + Merrill arc, a no-repeat mechanics registry, and a strict two-stage pipeline (1-page Markdown spec before any UI code or art). Use when planning, drafting, reviewing, or refactoring interactive multi-lesson programs.
---

# Interactive Program Design

A structured workflow for designing interactive learning and behavioral self-help programs (stress, anxiety, sleep, burnout, habits, communication, and skill-building) that transfer into real life.

## When to Use

- Designing a new multi-lesson interactive program from scratch.
- Drafting or refactoring an individual lesson before writing HTML/CSS/app code or generating illustrations.
- Auditing an existing lesson that feels like a passive textbook, a pointless mini-game, or a repetitive quiz.
- Planning an interaction map across multiple lessons so consecutive lessons feel genuinely distinct.

## When NOT to Use

- Writing static blog articles, SEO landing pages, or standalone clinical reference sheets.
- Designing open-ended conversational chatbot prompts without a structured lesson arc.
- Creating medical diagnostic tools, crisis triage flows, or medication guidance (those require licensed clinical governance).

## Four Failure Modes This Skill Prevents

1. **Dry textbook walls** — dense explanations and clinical jargon with no lived experience.
2. **Filler mini-games** — playful clicks or role-play choices that never transfer into real life.
3. **Quiz fatigue** — repeating the exact same "Scenario 1 of 4" or A/B quiz format in adjacent lessons.
4. **Vague reassurance** — empty slogans (such as "anxiety fades on its own") without explaining the actual mechanism in the body and mind.

---

## 1. Three Core Frameworks

### 1.1 BIT Model Adaptation (Mohr et al., 2014)

Adapted from David C. Mohr et al., *"The Behavioral Intervention Technology Model: An Integrated Conceptual and Technological Framework for eHealth and mHealth Interventions"*, **JMIR (2014)**.

The original BIT Model defines five questions: **Why** (aims), **What** (elements), **How-conceptual** (behavior-change strategies), **How-technical** (characteristics), and **When** (workflow). Before writing any UI code, distill those into a **4-part Lesson Passport**:

1. **Behavioral Goal (*Why*):** What concrete action will the learner perform in real life after this lesson? Avoid vague knowledge goals ("understand worry"); specify observable behavior ("separate a real problem from a 'what if' loop and write one next action").
2. **Human Mechanism (*How-conceptual*):** *Why and how* the reaction works in the body and nervous system, explained with a concrete everyday analogy (such as a smoke alarm, a mosquito bite, or sprinting) — never jargon alone and never empty reassurance.
3. **On-Screen Experience (*What + How-technical*):** One focused interactive mechanic that lets the learner *feel* the principle directly on screen.
4. **Real-Life Transfer (*When + Why*):** How the learner ties the skill to their *own* real situation and sets one specific rule for when to apply it next.

### 1.2 Action Mapping (Cathy Moore)

Run every single screen through one ruthless filter:

> **"Does this screen help the learner perform the target action in real life?"**

- Screen only entertains with no real-world transfer (arbitrary story forks, meaningless clicking)? **Delete it.**
- Screen lectures without grounding in lived experience or concrete examples? **Turn it into an interactive experience or cut it.**
- Text names a concept ("intolerance of uncertainty") without explaining *why* it happens? **Add the underlying mechanism.**

### 1.3 Puzzle-First + Merrill Arc (5–6 Screens per Lesson)

Inspired by **M. David Merrill's First Principles of Instruction** (activation, demonstration, application, integration) combined with a **Brilliant-style puzzle-first opening**:

1. **Screen 1 — Lived Paradox / Hook (No long intro):** Place the learner directly inside a recognizable paradox or brief micro-experiment so they feel the problem firsthand.
2. **Screen 2 — The Mechanism:** Plain, direct explanation of why the mind and body react that way.
3. **Screen 3 — One Dedicated Skill Mechanic:** An interaction that lets the learner *practice* the core skill, not answer trivia about it. Check the No-Repeat Registry (Section 2).
4. **Screen 4 — Personal Transfer:** The learner picks or writes their *own* real-life situation/habit and creates one concrete personal rule.
5. **Screen 5 — Experience-Based Recap (1 screen, 3 items):** Compact visual completion state plus three first-person takeaways:
   - `1.` What happened in the opening experience / why the mechanism works.
   - `2.` What skill was practiced during the lesson.
   - `3.` **What to try next time** — one concrete action.
6. **Screen 6 — Real-World Practice & Next Lesson Teaser:** One specific task tied to the situation chosen on Screen 4, with **one clear primary action button** (avoid competing secondary buttons like "Back to syllabus" on completion screens).

---

## 2. No-Repeat Mechanics Registry

**Hard rule:** Consecutive lessons may **never** reuse the same primary interactive mechanic. Two "pick A or B / Scenario 1 of 4" quizzes back-to-back are forbidden.

Before writing any lesson specs for a new program, create a registry table mapping every lesson number to its primary mechanic (see `references/mechanics-catalog.md` for 8 reusable patterns):

| Lesson | Target Action | Primary Mechanic | Different From Previous? |
|---|---|---|---|
| 1 | ... | ... | First lesson |
| 2 | ... | ... | Yes |
| 3 | ... | ... | Yes |

If two adjacent rows share a pattern, swap one before drafting copy.

---

## 3. Mandatory Two-Stage Pipeline

### Stage 1 — 1-Page Lesson Spec (Markdown, Before Any Code or Art)

Copy `references/lesson-spec-template.md` and produce one standalone Markdown document containing:
- Completed 4-part **Lesson Passport**.
- **Mechanics Registry** confirmation.
- **Verbatim copy for all 5–6 screens** (headings, body text, button labels, and feedback for every user branch).
- Completed **Pre-Ship Checklist** (Section 4).

**Gate:** Do **not** write HTML, CSS, SVG, app code, or generate illustrations until the Stage 1 spec is reviewed and approved. Changing words in Markdown takes seconds; rebuilding animated screens takes hours.

### Stage 2 — Build & Mobile Viewport QA

Only after Stage 1 is approved:
1. Build in your product's existing design system with strong typography hierarchy, readable contrast, and consistent button styling.
2. Pair visual assets in one cohesive art style per program.
3. Click through every branch on mobile viewports (`393×852` and `360×740`): zero JS errors, zero horizontal scroll, recap fits cleanly on one screen, animations never interrupt reading, and every button works end-to-end.

---

## 4. Pre-Ship Acceptance Checklist

- [ ] **Cold-reader clarity:** Every screen makes complete sense from scratch, with zero dangling pronouns or unexplained references ("waiting for the reply" without naming what reply).
- [ ] **Accurate continuity:** References to earlier lessons mention *only* what learners actually experienced and completed.
- [ ] **Natural, jargon-free voice:** Written in plain human language rather than clinical bureaucratese or empty motivational slogans.
- [ ] **No unverified promises or clutter:** Avoid arbitrary duration estimates on cards, decorative status pills, and unsupported clinical claims.
- [ ] **Varied everyday scenarios:** Adjacent lessons use distinct real-life settings (do not reuse the exact same workplace chat or doctor-visit example across every lesson).
- [ ] **Original examples & proper attribution:** Apply validated methods, cite primary research where used (e.g., Mohr et al., 2014), and write original scenarios instead of copying textbook tables verbatim.
- [ ] **Text before motion:** Keep opening reading calm; trigger interactive motion intentionally from a clear user action.
- [ ] **Single primary CTA on endings:** End each lesson with one unmistakable forward button.
