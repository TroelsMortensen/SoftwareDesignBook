# Workspace — Software Architecture Book

Session bootstrap for humans and AI agents. Read this first for project orientation. It is a map and contract index, not a second case study or style guide.

---

## 1. What this repo is

A teaching-focused software architecture book in LaTeX for software engineering students. Chapters share one domain case study (**Abyssal Watch**). The built PDF lives in `out/`.

Audience: students learning architecture for the first time, plus instructors using the material in class.

---

## 2. Repo map

| Path | Role |
| :--- | :--- |
| `main.tex` | Document root, preamble, packages, code listing styles |
| `main/book-content.tex` | Part/chapter include list (wire new chapters here) |
| `parts/<area>/<topic>/` | Chapter sources (introduction, architectural-styles, design-patterns, …) |
| `parts/.../assets/` | TikZ fragments and chapter-local assets |
| `authoring/` | Domain and style contracts (this folder) |
| `references.bib` | Bibliography (biblatex + biber) |
| `out/` | Built PDF |
| `Thoughts/` | Scratch notes and planning; not source of truth |
| `prompt.md` | Ad-hoc task dumps; not source of truth |

Chapters are pulled in with `\import{parts/.../}{filename}` from `book-content.tex`.

---

## 3. Authoring contract (pointers only)

Do not paste these rules into chats wholesale. Open the file that matches the job.

| Need | File |
| :--- | :--- |
| Always-on LaTeX / structure mechanics | `.cursorrules` |
| Domain names, entities, invariants | `authoring/Case.md` |
| Use-case catalog (`UC-xx`) | `parts/introduction/use-cases.tex` |
| Chapter voice and prose | `authoring/ProseStyle.md` |
| Code listing shape and Java style | `authoring/CodeFormattingRules.md` |
| TikZ color / diagram palette | `authoring/DiagramColors.md` |
| Package / folder trees (`\dirtree`) | `authoring/PackageDiagramSkill.md` |
| UML class diagrams (TikZ) | `authoring/ClassDiagramSkill.md` |
| Editorial chapter review | `.cursor/skills/chapter-review/SKILL.md` (+ `checklist.md`) |

**Prose gold standard:** match the tone of `parts/architectural-styles/hexagonal/hexagonal.tex`.

---

## 4. Working conventions

- **New chapter:** create `parts/<area>/<topic>/<name>.tex`, then add an `\import{...}` line in `main/book-content.tex`.
- Prefer `\import` / `\input` for chapters and TikZ fragments.
- Every `\chapter`, `\section`, and `\figure` needs a `\label{}` in the form `type:name` (e.g. `sec:observer_pattern`, `ch:hexagonal`).
- Diagrams: PlantUML for logic/flows; TikZ for precise architectural layouts. When deferring drawing, use `\tododiagram{...}` and `\diagramplaceholder{...}`.
- Deferred cross-refs: `\todo`, `\todoinref`, `\todoextref`, `\todofix`, `\todobig` as appropriate.
- Code blocks: `\needspace{...}` then `ridercode` (see `.cursorrules` and `CodeFormattingRules.md`).
- Citations: biblatex + `\autocite{}`; bibliography in `references.bib`.
- **Do not** add LaTeX packages without asking; preamble lives in `main.tex`.

---

## 5. Current focus / WIP

Update this section as work shifts. Snapshot based on `main/book-content.tex` and chapter stubs:

**Architectural styles**

- Done-ish: what-is-architecture, 2-layered, hexagonal
- Substantial / active: 3-layered, functional-core-imperative-shell
- Part shells still empty in ToC: Architectural Patterns, Design Principles, Test

**Design patterns**

- Draft / needs review: boundary-factory (`\todobig{Review this chapter}`)
- Stub intro: what-are-design-patterns
- Draft / needs review: data-access-object; unit-of-work (first full draft from chat-tree spec)
- Stubs (“To be written.”): option, transaction-script, data-transfer-object, decorator

---

## 6. Agent do / don’t

**Do**

- Start from this file + the user’s task.
- Use Case.md vocabulary; do not invent synonyms for Breach, Kaiju, Mission, etc.
- Match pedagogical *we* and authorial *I* from ProseStyle.md.
- For chapter reviews (“what’s missing?”, “what can be improved?”, editorial pass), follow `.cursor/skills/chapter-review/SKILL.md`: findings and proposed fixes only until the user approves edits.
- Load deep authoring docs only when needed (see usage below).

**Don’t**

- Rewrite finished chapters unless asked.
- Dump Case / Prose / Code / Diagram rules into every reply.
- Add preamble packages, new parts structure, or rename canonical domain terms unilaterally.

### Suggested chat usage

```text
New chat: @authoring/Workspace.md + short task
+ Case.md when inventing examples
+ ProseStyle.md when drafting/rewriting chapter prose
+ CodeFormattingRules.md when writing listings
+ DiagramColors.md when authoring TikZ
+ PackageDiagramSkill.md when creating package / folder trees
+ .cursor/skills/chapter-review/SKILL.md when reviewing a chapter editorially
```
