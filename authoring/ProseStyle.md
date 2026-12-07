# Prose Style — Software Architecture Book

Use this file whenever you write or rewrite **chapter prose** in this book (LaTeX under `parts/`). It is the voice contract for human and AI authors.

For **code listings**, follow `CodeFormattingRules.md`.
For **domain names**, follow `Case.md`. For **use-case ids** (`UC-xx`), follow `parts/introduction/use-cases.tex`.
For **LaTeX structure** (labels, `\include`, citations, listings), follow `.cursorrules`.

---

## Reference chapter (gold standard)

When in doubt, match the voice of:

[`parts/architectural-styles/hexagonal/hexagonal.tex`](parts/architectural-styles/hexagonal/hexagonal.tex)

That chapter is the finished tone the book aims for: a teacher thinking with the reader, step by step, with concrete Abyssal Watch examples and honest trade-offs. Prefer sounding like **that** over sounding like polished marketing copy or slide notes.

---

## Audience and stance

- Readers are **software engineering students** learning architecture for the first time.
- Tone is **professional but pedagogical**: a lecture that became a chapter, not a whitepaper and not a slide deck.
- Prefer **we** when guiding (“we keep application logic in the center…”, “we deliberately delay technology choices…”).
- Use **I** freely for judgment, preference, or provisional choices (“I try to stick to inbound and outbound…”, “I keep the interfaces small here…”, “At the time of writing, I am unsure…”). That authorial presence is part of the voice, not a defect.
- Assume goodwill and curiosity. Do not talk down. Do not over-hedge with empty caveats.

---

## Target voice (what “good” sounds like)

Write like a clear spoken lecture that was lightly edited into print:

- **Connected paragraphs** that earn the next listing or figure.
- **Concrete Abyssal Watch examples** when a claim would otherwise stay abstract.
- **Honest trade-offs and limits** (“common for this style, not a law of nature”; “pays off when…; question it when…”).
- **Thinking aloud is allowed**: simplify a diagram again, reserve the right to abstract details, admit a design choice is provisional.
- Slightly **human / imperfect** phrasing is fine. Do not “correct” the book into flawless corporate English. Clarity matters more than elegance.
- Mix **short punch lines** with medium explanatory sentences. Occasional one-sentence paragraphs are fine when they land a definition or contrast.

**Good (hexagonal register):**
> The hexagon is a visual metaphor, not a geometric requirement. It reminds us that the core should be reachable from many directions without being rewritten for each one.

**Good (worked example, spoken):**
> I keep the interfaces small here. But sometimes you may want to group multiple related operations into a single interface.

**Good (why before code):**
> Because we are building bottom-up, the first design artifact is still the tables. For UC-07 we need two of them and one foreign key…

**Bad (slide notes):**
> We start with the database because the schema is the blueprint. A Scout Vessel is assigned to one Command Carrier.

**Bad (AI-verbose / over-polished):**
> It is important to note that, in the context of a data-centric three-layered architecture, one might consider beginning with the relational schema as a foundational artifact that subsequently enables…

**Also bad (over-editing the author):**
Turning every casual sentence into symmetrical, brochure-perfect prose. If the draft already sounds like the hexagonal chapter, preserve that register.

---

## Length and density (the balance)

Keep **code examples short**. Prose may be longer than the code—but not padded.

| Aim | Avoid |
| :--- | :--- |
| 1–3 short paragraphs before a listing | A single announcement sentence, then code |
| One clear teaching point per paragraph | Kitchen-sink paragraphs that teach five ideas |
| Enough connective tissue to say *why* | Caption-speak: “Code snippet X shows Y.” as the whole paragraph |
| Occasional bullet list for true inventories | Bullet lists that replace explanation |
| Casual “notice how…” commentary on figures | Describing the figure only in the caption |

**Rule of thumb for walkthrough sections:**  
Situation → decision / why → listing → what to notice.  
Each of those can be brief; none should be only a stage direction.

In long examples (as in hexagonal), it is fine to say you are abstracting details to keep the chapter readable—then do so.

---

## Structure of teaching prose

When introducing a concept or walking through a use case:

1. **Orient** — where we are in the argument or build order.
2. **Motivate** — what problem or pressure this step answers.
3. **Show** — listing, figure, or schema sketch.
4. **Notice** — one or two observations (trade-off, smell, invariant, dependency direction).

Cross-references (`Section~\ref{…}`, `Code snippet~\ref{…}`, UC-XX) belong in the prose, but they should not *be* the prose. Prefer teaching first, then pointing:

> Next, we have the implementation of the port in Code snippet~\ref{…}. It confirms a detection by linking a new Kaiju to its origin Breach…

Over:

> Code snippets~\ref{a}--\ref{c} form the full service.

(The second form is fine once, as a map; do not use it as every bridge.)

Step headings (“Step 1…”, “Again, we can simplify…”) are welcome when the chapter is built as a progressive construction, as hexagonal is.

---

## Prefer / avoid (checklist for agents)

### Prefer

- Teaching *why* before or after *what*.
- Case-study nouns: Command Carrier, Scout Vessel, Breach, Kaiju, Mission (canonical terms from `Case.md`).
- Use-case ids when a worked example is a named catalog entry: `(UC-07)`.
- Contrasts that teach: inside vs outside; ports vs adapters; requires vs provides; structural integrity vs policy.
- Soft warnings and smells: “prefer not to…”, “ports and adapter folders are not enough…”, “that friction is a signal…”.
- Explicit preferences and delayed decisions: “we intentionally start here…”, “we deliberately delay technology choices…”.
- `\texttt{}` for types, methods, packages, and table/column names in running text.
- Spelling and rhythm that match nearby chapter text (`behaviour` appears in this book; do not force a US/UK rewrite mid-chapter).
- Trailing **and** on the last bullet when that matches surrounding lists (hexagonal does this often).

### Avoid

- **Slide voice:** stacked one-line claims with no glue.
- **Announcement voice:** “Finally we…”, “Next we…”, “It is time to…” stamped on every subsection (transitions are fine; templates are not).
- **AI filler:** “It is important to note”, “In conclusion”, “comprehensive”, “robust solution”, “leverage”, “delve into”, “in today’s landscape”.
- **Brochure polish:** rewriting warm, spoken prose into symmetrical executive summary language.
- **False precision / hype:** “industry best practice”, “always”, “never” unless you mean it and say why.
- **Symmetry padding:** three parallel bullets when two sentences would teach better—unless the list is a genuine inventory (benefits, mistakes, when-to-choose signals).
- **Restating the listing** line-by-line unless the reader must see a non-obvious ordering or invariant.
- **Marketing bold:** bold sparingly for a term of art on first emphasis.
- **Meta-tutorial about the book’s formatting** unless the reader needs it to understand the point.

---

## Voice anti-patterns (from real drafts)

| Anti-pattern | Fix |
| :--- | :--- |
| “X. Y. Z.” as three disconnected facts | Merge into one paragraph with cause → effect or contrast |
| Bold label bullets as the whole lesson | Turn into prose; keep a short list only if scanning helps |
| “The `add` method validates, enforces, builds, and persists” | Say what *matters* (interesting rule vs ordinary validation) |
| “Together, snippets A–C form the class” as closing | Close with the takeaway, then optionally point at the refs |
| Perfect parallel template for every subsection | Vary rhythm; progressive “step” chapters may be more linear |
| Over-smoothing the author’s spoken asides | Keep “I keep…”, “Let’s…”, “Notice how…” when they teach |

---

## Consistency with code and domain

- Prose should match the **code that follows** (names, omitted pieces, what is left abstract).
- If the listing is simplified, **say so once** (“Constructor omitted for brevity”, “I reserve the right to abstract away some details”)—then move on.
- Do not invent new domain synonyms; extend `Case.md` if a chapter needs new vocabulary.
- When a future cross-reference is missing, use the project’s `\todo{…}` / `\todoinref{…}` conventions—do not invent fake section numbers.

---

## Mini self-check before finishing a prose edit

1. Would this read aloud like the hexagonal chapter, or like slide notes / brochure copy?
2. Did I explain at least one *why* or *trade-off*, not only *what*?
3. Is any paragraph only a caption for the next listing?
4. Can I delete a sentence without losing meaning? If yes, delete it.
5. Did I avoid AI filler—and also avoid over-polishing natural teacher voice?
6. Do type/method/package names use `\texttt{}`, and are `_` / `&` escaped in LaTeX text?

---

## Scope note

This file governs **narrative prose**. It does not replace:

- `CodeFormattingRules.md` — Java listing shape, captions, splits, minipage rules  
- `.cursorrules` — LaTeX chapter mechanics  
- `Case.md` — domain baseline  

When instructions conflict: **domain truth** from `Case.md`, **listing mechanics** from `CodeFormattingRules.md`, **voice** from this file (anchored on the hexagonal chapter).
