# Exam Generator

A reusable AI agent skill for generating, blind-reviewing, revising, and exporting reference exams from course materials or integrated study notes.

Exam Generator supports midterm exams, final exams, and standalone practice sets across multiple subjects and formats (multiple-choice, true/false, short-answer, essay, programming, and mixed exams) without requiring per-subject configuration files.

## What This Skill Does

By default, invoking the skill runs the full **Generate → Review → Revise → Export PDF** pipeline in a single request using isolated subagents, while still supporting single-step execution when requested:

1. **Generate** — Creates an answer-free draft exam (`work/exam.md`), a bias-free specification (`work/exam-context.md`), and an options-only payload (`work/exam-options.md` for MCQs/True-False) using anti-spoiler stems, calculator-resistant algorithm questions, classroom code/notation alignment, error-path distractors, cross-run deduplication, and Python verification.
2. **Review** — Runs an isolated Reviewer subagent with a parallel two-pass blind review powered by lightweight **Helium** subagents (`1A` blind open-ended solving to harvest realistic error paths + `1B` options-only cue-leakage auditing saved to `work/review-blind.md`), followed by independent Python verification, partial-answer leakage checks on multi-part MCQs, independent answer key generation, and concrete distractor/stem rewrite proposals in `work/review.md`.
3. **Revise** — Runs an isolated Reviser subagent to verify findings and answer keys, apply error-path distractors and anti-spoiler fixes, shuffle MCQ letters once, run Python regression checks (plus `Mini-1B` Helium cue-leakage re-checks when 3+ MCQs change), and finalize `exam-final.md`.
4. **Export PDF** — Faithfully typesets `exam-final.md` into `exam.pdf` (auto-detecting available tools such as LuaLaTeX, XeLaTeX, or Typst without modifying system installations), visually inspects every page, and cleans up all temporary build artifacts (`Zero-Clutter Policy`).

## Supported Inputs & Ecosystem Integration

- Course materials: Markdown/text, PDFs, images, lecture slides, exercises, question banks, and one or multiple reference exams.
- Integrated study ecosystem (optional):
  - `summary`: `Tóm tắt/<Course>.md` + `Tóm tắt/source/summary-context.md` (with `Math` / `Physics` / `Theory` / `Hybrid` subject profiles).
  - `socratic-study-bridge`: `Tóm tắt/source/tutor-state-<Course>.md` (targeting weak `subskill <= 3/5` and recorded `Misconceptions`).

## Output Layout

Each exam run is stored in its own directory (by default `outputs/exams/<subject>/<exam-type>/<run>/`):

```text
outputs/exams/<subject>/<exam-type>/<run>/
├── exam-final.md           # Finalized Markdown exam (with answer key as configured)
├── exam.pdf                # Visually verified PDF exam
├── work/                   # Intermediate Generate & Review files
│   ├── exam.md             # Answer-free draft exam
│   ├── exam-context.md     # Run specification & calibration scale (bias-free)
│   ├── exam-options.md     # Options-only payload (when MCQs/True-False exist)
│   ├── review-blind.md     # Blind options-only audit report (Pass 1B)
│   └── review.md           # Independent answer key & review report
└── build/                  # Clean .tex/.typ source and figure assets only
```

## Difficulty Scale (1–5)

| Level | General meaning |
| :--- | :--- |
| **1** | Baseline or reference difficulty (supports single or combined multi-exam benchmarks) |
| **2** | Slightly more demanding |
| **3** | Clearly more demanding |
| **4** | High difficulty with substantial multi-step reasoning |
| **5** | Maximum discrimination within scope ("chặn 10") |

The five-level scale is recalibrated per course and run. See [`references/generate.md`](references/generate.md) for details.

## Repository Structure

```text
exam-generator/
├── README.md
├── LICENSE
├── SKILL.md                 # Workflow orchestration, model routing, and output contract
└── references/
    ├── sources.md           # Source roles, classroom notation alignment, and ecosystem links
    ├── generate.md          # Generation rules, difficulty calibration, and distractor design
    ├── review.md            # Two-pass Helium blind review and independent verification
    ├── revise.md            # Verified revision, Python regression, and Mini-1B re-check
    └── export-pdf.md        # OS-agnostic PDF typesetting, visual QA, and Zero-Clutter cleanup
```

## License

This project is licensed under the MIT License. See [`LICENSE`](LICENSE) for details.
