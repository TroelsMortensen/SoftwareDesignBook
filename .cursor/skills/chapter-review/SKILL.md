---
name: chapter-review
description: >-
  Runs an editor-style editorial pass on a LaTeX book chapter: pedagogy,
  consistency, prose, code listings, diagrams, cross-refs, and PDF layout.
  Reports findings and proposes fixes without applying them. Use when reviewing
  a chapter, asking what is missing, what can be improved, polishing before
  calling a chapter done, or requesting an editorial / consistency check.
---

# Chapter Review (Editorial Pass)

Review **one** chapter at a time. Default mode is **findings + proposed fixes only**.
Do **not** edit the chapter (or related files) until the user explicitly approves
a fix pass.

Vague prompts such as “what can be improved?” or “am I missing something?” mean:
run this skill in full.

## Contracts to load

Read before judging:

| Always | When relevant |
| :--- | :--- |
| `authoring/Workspace.md` | |
| `authoring/ProseStyle.md` | |
| `.cursorrules` | |
| | `authoring/Case.md` — domain examples / SCN / INV |
| | `authoring/CodeFormattingRules.md` — listings |
| | `authoring/DiagramColors.md`, `authoring/ClassDiagramSkill.md`, `authoring/PackageDiagramSkill.md` — TikZ / trees |

Detailed editor questions live in [checklist.md](checklist.md). Run every section;
skip only if genuinely N/A and say so in the report.

## Workflow

1. **Orient** — What is this chapter teaching? Who is the reader? What does “done” mean here?
2. **Read** — Full chapter `.tex`. Skim other chapters only for contracts/examples this chapter cites or contradicts.
3. **Checklist** — Work through [checklist.md](checklist.md).
4. **Layout pass** — Prefer compiling when practical; else use `out/main.pdf` if `main.tex` currently imports this chapter.
   - Log: Overfull boxes, undefined refs (`??`), missing citations.
   - Pages: diagram text overflow/wrap, listing line wrap, half-empty pages, figure far from its first reference, float past section (project uses `placeins`).
   - If compile is impossible, say so and review source-only for layout risks.
5. **Report** — Deliver the report below. **Stop.** Propose fixes in enough detail to apply later; do not apply them yet.

## Report format

Lead with 2–3 sentences: overall readiness and the highest-leverage issues.

Then group findings under these headings (**omit empty groups**):

1. **Blocking inconsistencies**
2. **Missing teaching payoff**
3. **Too concise / under-explained**
4. **Structure and redundancy**
5. **Prose and pedagogy**
6. **Code and listings**
7. **Diagrams and packages**
8. **Cross-refs and TODOs**
9. **Layout / PDF**
10. **Typos and microcopy**

For each finding include:

- **Where** — `\label`, line range, or listing/figure id
- **Severity** — Critical / Should fix / Nice to have
- **Why it matters** — for a student reader
- **Proposed fix** — concrete wording, listing change, or diagram tweak

If the chapter is large, end with a **priority shortlist** (top 3–5).

Do not use emoji severity markers.

## After the report

Wait for the user. Only apply fixes when they clearly ask (e.g. “go ahead”, “apply the shortlist”).
If they approve a subset, change only that subset.

## Out of scope

- Auto-editing without approval
- Full-book multi-chapter review in one pass (related chapters only for consistency)
- Adding preamble packages without asking
