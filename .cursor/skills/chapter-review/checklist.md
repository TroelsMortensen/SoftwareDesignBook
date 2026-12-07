# Chapter Review Checklist

Editor questions for one LaTeX chapter. Answer each section; do not treat this as a
vague “improve anything” pass. Ground judgments in the authoring contracts, not
generic writing advice.

When proposing fixes, prefer the book’s voice (`authoring/ProseStyle.md`, hexagonal
as gold standard) and Case vocabulary (`authoring/Case.md`).

---

## 1. Pedagogical arc

- [ ] Does the chapter open with a concrete problem (preferably Abyssal Watch / SCN / INV) before the pattern name becomes the point?
- [ ] Is the arc clear: problem → pattern → structure → apply → (optional) variations / edge cases → trade-offs / when-to-use?
- [ ] Does the introduction promise match the body (topics named early appear; variations are not smuggled into “required” reading without a bridge)?
- [ ] If the author intends “basic pattern first, then optional depth,” is that visible (intro sentence and/or bridge before variation sections)?
- [ ] Are forward references earned (a real tension appears before “see Chapter X”)?

---

## 2. Case and domain fidelity

- [ ] Are entity and use-case names canonical (`Case.md` entities; `UC-XX` from `parts/introduction/use-cases.tex`; `INV-XX`)?
- [ ] Are there invented synonyms or casual renames that will confuse cross-chapter reading?
- [ ] Do worked examples stress the architectural point the chapter needs from that use case (catalog cards stay thin; chapter focus may reinterpret)?

---

## 3. Contract consistency (blocking when wrong)

Students notice contradictions. Check the closed loop:

- [ ] **Prose ↔ interface listings** — method names, return types, throw vs soft-miss behaviour match the narrative.
- [ ] **Interface ↔ implementation sketches** — same miss policy, same id strategy (generated vs client-assigned), same exception types.
- [ ] **Listings ↔ diagrams** — operations shown on UML match listings (or prose explicitly says “diagram shows future finders / omitted methods”).
- [ ] **Listings ↔ package / folder trees** — types mentioned in prose appear in the tree if the tree claims to be “typical layout”; no orphan types in the tree that the chapter never defines.
- [ ] **Caller / service ↔ DAO contracts** — if a service is shown, it uses the chapter’s vocabulary (`create` vs `save`, throw vs `Optional`, id types).
- [ ] **One story for absence** — null vs throw vs `Optional` is progressive or explicit; baseline and “variation” are not silently contradictory. List finders: empty list vs exception is stated.
- [ ] **Exception model** — store failure vs not-found are distinguished the way the prose claims (siblings vs hierarchy); listings agree.
- [ ] **Cross-chapter examples** — if the report points at another chapter’s full example, flag material mismatches (method names, return types) as Should fix or note for later alignment.

---

## 4. Missing teaching payoff

- [ ] Is the motivating use case closed with a short caller (service / use case) that shows *no* SQL in business code—or is the payoff only asserted?
- [ ] If write contracts are described (`create` returns id, `update`/`delete` fail loud), is at least one write-path sketch present, or is the gap called out?
- [ ] Are “benefits” (testability, swap store, single place for SQL) either shown lightly or honestly deferred to other chapters without fake concreteness?
- [ ] Are expensive-looking claims (transactions, N+1, capacity races) illustrated with a short scenario, not only named?

---

## 5. Too concise / under-explained

Flag decisions that are stated without *why* or without a contrast:

- [ ] Trade-offs asserted but not shown (named finders vs criteria object; count query vs load-all; generic `Dao<T>` vs explicit interfaces; join-table DAO vs FK lists vs aggregate).
- [ ] “Custom” DAO methods justified (or the explosion risk named).
- [ ] Audience-sensitive topics (generics, ORMs, hexagonal ports) framed so a first-time reader is not assumed to already know them—or explicitly marked as optional/later.
- [ ] Caption-only bridges (“Code snippet X shows Y”) where a teaching sentence is missing (`ProseStyle.md`).

---

## 6. Structure and redundancy

- [ ] Is the same explanation repeated in two sections (e.g. exception wrapping before and in a dedicated section)? Prefer one home + forward/back reference.
- [ ] Are variation sections clearly after the “basic pattern is complete” bridge?
- [ ] Do `\section` / `\subsection` that need labels have `\label{type:name}` (chapter, section, figure; listings use `lst:`)?
- [ ] Is figure reference style consistent enough (`Figure~\ref` / `\Cref` vs bare “figure \ref”)?
- [ ] Open-problems / later sections that only repeat earlier warnings (e.g. upsert twice)—trim or cross-ref.

---

## 7. Prose and pedagogy (`ProseStyle.md`)

Run the prose mini self-check; also look for:

- [ ] Slide voice or stacked one-line claims with no glue
- [ ] AI filler (“it is important to note”, “robust”, “leverage”, …)
- [ ] Brochure polish that erased teacher voice (`we` / authorial `I`)
- [ ] Domain terms in `\texttt{}` where they are type/method/package/column names; prose escapes `_` and `&`
- [ ] Honest trade-offs and limits, not false “always/never” without justification

---

## 8. Code and listings (`CodeFormattingRules.md`)

- [ ] Every `ridercode` has `\captionof{codesnippet}{...}` and `\label{lst:...}`
- [ ] `\needspace{...}` before listings; `minipage` + preceding `\vspace` when body prose follows
- [ ] Line length / Allman braces / split long classes at shell vs method boundaries
- [ ] Listings teach one focal idea; omitted pieces are said once
- [ ] SQL uses bound parameters in JDBC sketches; try-with-resources where connections/statements appear
- [ ] Helper seams (`mapRow`, `getConnection`) match the pedagogy (stub vs full)

---

## 9. Diagrams and package trees

- [ ] TikZ class diagrams follow `ClassDiagramSkill.md`; colors from `DiagramColors.md` / preamble styles—not one-off inline palettes unless already chapter-local
- [ ] Placeholder type names in generic diagrams are readable (no overflow/wrap inside fixed-width nodes); widen or `\resizebox` if needed
- [ ] Package/`dirtree` diagrams follow `PackageDiagramSkill.md` and match the chapter’s claimed layout
- [ ] Diagram captions teach; body prose does not only restate the caption

---

## 10. Cross-refs, citations, TODOs

- [ ] Undefined refs to **unwritten** chapters are acceptable if marked `\todoinref{...}` (or equivalent); bare `\ref{ch:...}` to missing labels without a TODO is a finding
- [ ] Refs to **existing** labels in the built book that show `??` because the chapter is not in `main.tex` — note as build/include issue, not necessarily chapter prose error
- [ ] `\autocite{}` where claims lean on external sources; bibliography keys exist in `references.bib`
- [ ] `\todo` / `\tododiagram` / `\todofix` text is actionable, not vague

---

## 11. Layout / PDF

When a PDF (or compile) is available:

- [ ] Overfull `\hbox` introduced by long `\texttt{...}` — rephrase so breaks are possible
- [ ] Figures appear shortly after first reference; not stacked far below past unrelated floats (section barriers via `placeins`)
- [ ] Code boxes not clipped; listings near page-height budget split per CodeFormattingRules
- [ ] Half-empty pages: distinguish “next listing truly does not fit” from false early breaks
- [ ] UML/interface nodes: method lines wrap awkwardly or collide — fix widths/fonts

When PDF is unavailable: list layout risks visible from source (huge unbroken `\texttt`, figure-only pages, missing `\needspace`).

---

## 12. Typos and microcopy

- [ ] Grammar, spelling (US/UK consistency with nearby chapters; book often uses *behaviour*)
- [ ] Straight `"` vs LaTeX ```` `` '' ```` where needed
- [ ] Wrong method/finder names in prose vs code
- [ ] “five methods” / counting errors after CRUD lists
- [ ] `\texttt{}` around type and exception names introduced in prose

Prefer a compact table: location | current | suggested.

---

## Priority shortlist heuristic

Prefer for the top 3–5:

1. Contradictions students will hit while coding along
2. Missing payoff for the chapter’s motivating scenario
3. Exception / absence policy clarity
4. Diagram–code drift
5. Layout that makes diagrams or listings unreadable

Defer pure style polish and Nice-to-have depth unless the chapter is already consistent.
