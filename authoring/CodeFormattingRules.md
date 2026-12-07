# Code Formatting Rules for PDF Listings

These rules are optimized for Java snippets rendered in LaTeX/PDF where
line numbers and code box width can cause awkward auto-wrapping.

## 1) Line Length and Wrapping Strategy

- Hard maximum: 65 characters per line.
- Soft maximum: 55 to 60 characters; proactively wrap before hitting 65.
- Never rely on automatic PDF line wrapping for readability.
- Prefer "narrow and tall" code over dense horizontal code.

## 2) Indentation and Spacing

- Use 4 spaces per indentation level (no tabs).
- Continuation lines get one extra indent level (+4 spaces).
- Use one blank line between logical phases in a method body.
- Keep one statement per line.

## 3) Braces and Block Shape

- Use Allman style everywhere:
  - Classes/interfaces/enums
  - Methods/constructors
  - if/else, loops, switch, try/catch/finally
- **Exception — empty `record` bodies:** when a `record` declares components only and has
  no methods, no compact constructor, and no other members, put the closing brace pair
  immediately after the header's closing `)` on the same line: `){}`. Do not place `{` and
  `}` on separate lines; that wastes vertical space in PDF listings for no readability gain.
- Always use braces for control flow blocks, even single-line bodies.

## 4) Declarations and Signatures

- If a class declaration is long, break before `implements`/`extends`.
- One field declaration per line.
- If field type + name is long, split type and name across lines.
- For method signatures:
  - Default: keep the signature on one line when it fits under the soft maximum
    (including a single short parameter).
  - Use multiline only when:
    - there is more than one parameter, or
    - a single parameter (or the full signature) would exceed the soft maximum, or
    - the parameter is annotated and that line approaches the soft maximum
      (see section 14).
  - When multiline: one parameter per line; closing `)` on its own line.
- Keep annotations on separate lines above the declaration.

## 5) Method Calls and Chains

- Keep short method calls inline only if comfortably below soft limit.
- For long argument lists:
  - Break after `(`.
  - One argument per line.
  - Closing `)` on its own line.
- For chained calls, break before each dot and align chain segments.

## 6) Assignments and Expressions

- For long assignments, break after `=`.
- For long constructor/factory calls, place arguments vertically.
- For long boolean expressions, wrap across lines consistently
  (prefer breaking before `&&`/`||`).
- Avoid complex ternaries in book snippets; prefer `if/else`.

## 7) Generics and Complex Types

- Keep simple generics inline (`List<String>`).
- For complex nested generics, break inside `<...>` at comma boundaries.
- If needed, simplify shown type shapes to improve pedagogical readability.

## 8) Lambdas and Functional Style

- Keep tiny single-expression lambdas inline.
- For non-trivial lambdas, use block form with normal brace rules.
- Prefer method references when they reduce visual noise.

## 9) Comments and Teaching Clarity

- Comments explain intent ("why"), not syntax ("what").
- Use short phase comments before non-obvious logic sections.
- Group method body into readable chunks:
  - Load/validate
  - Build object
  - Persist
  - Publish/integrate
  - Return

## 10) Imports and Member Ordering (Full-File Snippets)

- Import grouping:
  - JDK imports
  - Third-party imports
  - Project imports
- Sort imports alphabetically within each group.
- Class member order:
  - Constants
  - Fields
  - Constructors
  - Public methods
  - Protected/package methods
  - Private helpers

## 11) Captions and Labels (Required)

Every `ridercode` listing in the book **must** have both:

- a `\captionof{codesnippet}{...}` immediately after `\end{ridercode}`, and
- a `\label{lst:...}` on the following line.

This applies to short single listings and to every fragment of a split listing
(section 15). Captions enable the list of code snippets and cross-references;
labels must be unique book-wide. Prefer the `lst:` prefix and a descriptive
kebab-case name.

### When to wrap in a `minipage`

Wrap the listing, caption, and label in a `minipage` **only when ordinary body
prose follows the listing** (one or more paragraphs of chapter text).

A bare `\captionof` after `ridercode` (tcolorbox) can leak `\parindent=0` into
those following paragraphs, so later body text loses indentation. The `caption`
package also recommends using `\captionof` inside a group or environment such as
`minipage`.

**Do not wrap** when the listing is immediately followed by a structural break
that makes the leak irrelevant or invisible, for example:

- a new `\section` / `\subsection` / `\subsubsection`,
- another listing with no intervening body paragraphs,
- end of the chapter.

### Spacing above the black box

- **Unwrapped listings:** the global `before skip` on `ridercode` in `main.tex`
  opens the gap above the box. No per-listing `\vspace` is required.
- **`minipage`-wrapped listings:** that `before skip` sits *inside* the minipage
  and usually does **not** open the gap under the preceding prose. Put an explicit
  `\vspace{0.75\baselineskip}` (or `\medskip` / `\bigskip`) **before**
  `\begin{minipage}`.

### Pattern without `minipage` (no body prose after)

```latex
\needspace{12\baselineskip}
\begin{ridercode}{Java}
public final class Example
{
    // ...
}
\end{ridercode}
\captionof{codesnippet}{\texttt{Example} short description}
\label{lst:example-short-description}

\section{Next Section}
```

### Pattern with `minipage` (body prose follows)

```latex
\needspace{12\baselineskip}
\vspace{0.75\baselineskip}
\noindent
\begin{minipage}{\textwidth}
\begin{ridercode}{Java}
package presentation;

import persistence.JdbcKaijuDao;

public final class ConfirmDetectionController
{
    private final JdbcKaijuDao kaijuDao;

    // ...
}
\end{ridercode}
\captionof{codesnippet}{\texttt{ConfirmDetectionController} imports a concrete DAO}
\label{lst:confirm-detection-controller}
\end{minipage}

Here a JavaFX controller in \texttt{presentation} imports a concrete DAO...
```

Caption guidance:

- Name the type, method, or idea the listing teaches (for example
  `\texttt{KaijuEntity} JPA persistence model`).
- For split fragments, name the fragment, not the whole compilation unit
  (see section 15).
- Use `\texttt{}` for class and method names in the caption.
- After a wrapped listing, the first following paragraph may still be unindented
  (normal LaTeX “first after display” behavior); later paragraphs must keep
  normal `\parindent`. If they do not, add or fix the `minipage` wrap.

## 12) PDF-Specific Safety Rules

- Manually split long literals (URLs, SQL, JSON, regex) for readability.
- Avoid "almost too long" lines; small edits can trigger ugly auto-wrap.
- **Page height:** roughly 45 lines of Java inside one `ridercode` block is the soft
  maximum for a single printed listing. Line numbers, the caption, float padding, and
  surrounding prose consume the rest of the page; listings longer than ~50 lines often
  clip. When a snippet approaches the limit, split it (section 15) rather than shrinking
  font or hoping LaTeX will float it elsewhere.
- Re-check visual output in PDF after formatting changes or after splitting a listing.
  If body prose follows a listing, check that later paragraphs still indent and that
  there is a clear gap above the black box (section 11).

## 13) Quick Decision Checklist

For each line/snippet, ask:

1. Is this line over 55 characters?
2. If this is a signature, declaration, call, or chain: does it *need*
   vertical form (length or multi-arg), or would inline still sit under
   the soft max?
3. Will this render cleanly with line numbers in the PDF box?
4. Are logical steps separated with blank lines?
5. Would a new reader parse this in one pass?
6. Does the listing have `\captionof{codesnippet}{...}` and `\label{lst:...}` (section 11)?
7. If ordinary body prose follows: is the listing wrapped in
   `\begin{minipage}{\textwidth}...\end{minipage}` with `\vspace{...}` before the
   minipage (section 11)?
8. Is the listing under the page-height budget (section 15)? If not, where should it split?
9. If body prose follows, do later paragraphs still show normal indentation in the PDF?

## 14) Edge Cases Discovered During Chapter Formatting

- Apply annotation rules consistently:
  - Keep each annotation on its own line above the target declaration.
  - If an annotation has a long argument list, wrap those arguments
    vertically using the same call-argument rules.
- For method signatures with a single annotated parameter:
  - If the line approaches soft max, force multiline signature formatting.
  - Keep parameter annotation with its parameter line.
- Apply chain-wrapping rules in all contexts, not only assignments:
  - Return statements
  - Assertions in tests (`assertTrue`, `assertThat`, etc.)
  - Nested expressions where chains appear
- Keep Allman brace style even for very short declarations:
  - Small interfaces
  - Small classes
  - Records with a non-empty body
- Add explicit record formatting rules:
  - If a record header is non-trivial, place one component per line.
  - **Empty body:** after the last component line, close with `){}` on one line (see
    section 3). Example:
    ```java
    public record SensorReading(
        double bearingDegrees,
        double distanceMetres
    ){}
    ```
  - **Non-empty body:** use normal Allman braces; keep closing `)` on its own line, then
    `{` on the next line (methods, compact constructor, etc.).
- Extend generic wrapping guidance to generic method signatures:
  - For long type parameter lists, break at commas inside `<...>`.
  - Keep the generic and method header visually grouped.
- For pedagogical snippets, enforce conceptual chunking in methods:
  - Separate domain phases with blank lines even if code is short.
  - Use brief phase comments only when they improve reader scanning.

## 15) Splitting Long Listings

When one `ridercode` block would exceed the page-height budget (section 12), split it into
several smaller listings. Each fragment gets its own caption, `\label{lst:...}`, and
bridging prose in the chapter. Use the `minipage` + `\vspace` wrap from section 11 on any
fragment that is followed by ordinary body prose (including bridging paragraphs between
fragments). The hexagonal chapter's `TriangulateKaijuPositionService` (snippets
`lst:triangulate-service-class` through `lst:triangulate-service-compute-area`) is the
reference pattern for split boundaries.

### When to split

Split when **any** of these is true:

- The draft listing is **≥40 lines** inside `ridercode` (split before it reaches ~50).
- The listing contains **multiple teachable units** (several records, a class, and helpers).
- A class has a constructor plus **two or more** non-trivial methods worth discussing.
- A test class has **multiple `@Test` methods** each explained in prose.

Keep a single listing when it is short and teaches **one** focal idea (for example one pure
function or an honest-versus-dishonest contrast that still fits the budget).

### Split boundaries (priority order)

Split at natural boundaries, in this order:

1. **Type declarations** — group empty `record`s together; put records with behavior in
   their own listing.
2. **Ports and interfaces** — one interface per listing, or a small related group.
3. **Class shell** — header, fields, constructor; close the class and add
   `// methods follow in subsequent snippets` inside the braces when more methods exist.
4. **Public entry points** — one orchestration method per listing (`triangulate`,
   `reconcile`, a REST handler method).
5. **Private helpers** — one helper per listing, or group only if each body is very short.
6. **Tests** — one `@Test` per listing when tests are discussed individually.

### Multi-method class (preferred sequence)

1. **Shell listing** — `class` declaration, `implements`/`extends`, fields, constructor,
   closing `}`.
2. **Orchestration listing** — the main public method only; **do not** repeat the class
   wrapper. Annotations such as `@Override` or `@PostMapping` stay on the method.
3. **Helper listings** — one private method each, full signature and body, no class wrapper.
4. **Closing prose** — e.g. "Together, Code snippets~\ref{...}--\ref{...} form the full
   class."

### Function module plus types (FCIS style)

1. Empty value-type `record`s in one listing.
2. Records with behavior (for example a `from` factory) in their own listing.
3. Module shell — `final` class and private constructor.
4. Public static functions — one per listing when bodies are non-trivial.
5. Private helpers — separate listings or paired only if both are short.

### What each fragment must have

Same caption and label requirement as every listing (section 11), plus:

- A **distinct `\label{lst:...}`** using a shared prefix per logical file
  (for example `lst:fcis-kaiju-estimator-types`, `lst:fcis-kaiju-estimator-estimate-area`).
- A **caption that names the fragment**, not the whole compilation unit
  (for example "`estimateArea` (fusion stub)" rather than "full functional core").
- **Bridging prose** before or after — what this fragment shows and how it connects to the
  next; cross-reference prior fragments with `\ref`.
- **`\needspace{N\baselineskip}`** before each listing; scale `N` to the fragment height.
- If ordinary body prose follows the fragment: **`minipage` wrap + `\vspace` before it**
  (section 11).

### What to omit in continuation listings

- Do **not** repeat package declarations, imports, or the class header in method-only
  listings.
- Do **not** use `...` inside method bodies unless omitted code is genuinely irrelevant;
  prefer showing the full method in its own listing.
- The class-shell listing **may** end with `// methods follow in subsequent snippets`.

### Snippet-split checklist

1. Is the listing ≤45 lines inside `ridercode`?
2. Does it teach one focal idea?
3. Does it fit on one page with its caption in the PDF?
4. If not, have I split at record / class-shell / public method / helper boundaries?
5. If split, is there a "Together, snippets X--Y form …" (or equivalent) sentence?