# Package Diagram Skill (dirtree)

Use this skill whenever the user asks for a **package diagram**, **folder tree**, **Windows Explorer–style layout**, **source tree**, or **package structure** figure in LaTeX book chapters.

**Do not** use TikZ, PlantUML, `verbatim`, `lstlisting`, or hand-drawn trees for package layouts. Always use `\dirtree` with `\foldericon` / `\fileicon`.

---

## When to apply

- Showing how layers / hexes / modules map onto packages
- Comparing two layouts side by side (e.g. entities sibling vs nested)
- Growing a structure step by step across successive figures
- Showing files inside a feature folder
- Showing a package move/rename with strike-through (`\sout{...}`)

---

## Canonical templates

### Single tree (default)

```latex
\needspace{N\baselineskip}
\begin{figure}[h]
\centering
\begin{minipage}{0.8\textwidth}
\dirtree{%
.1 \foldericon\ src/.
.2 \foldericon\ presentation/.
.2 \foldericon\ persistence/.
}
\end{minipage}
\caption{Short caption describing what the tree shows.}
\label{fig:chapter_topic_packages}
\end{figure}
```

### Side-by-side comparison

```latex
\begin{figure}[htbp]
    \begin{minipage}[t]{0.48\textwidth}
        \dirtree{%
        .1 \foldericon\ src/.
        .2 \foldericon\ presentation/.
        .2 \foldericon\ persistence/.
        .2 \foldericon\ entities/.
        }
        \caption{Entities as a sibling package under \texttt{src}.}
        \label{fig:example_entities_sibling}
    \end{minipage}%
    \hfill
    \begin{minipage}[t]{0.48\textwidth}
        \dirtree{%
        .1 \foldericon\ src/.
        .2 \foldericon\ presentation/.
        .2 \foldericon\ persistence/.
        .3 \foldericon\ entities/.
        }
        \caption{Entities nested under the persistence package.}
        \label{fig:example_entities_nested}
    \end{minipage}
\end{figure}
```

Notes for side-by-side:
- Use `[t]` on both minipages so tops align.
- Put `%` immediately after the first `\end{minipage}` (no space before `%`).
- Use `\hfill` between minipages.
- Each minipage gets its **own** `\caption` and `\label`.
- Prefer `0.48\textwidth` each; for a single narrower tree, `0.45`–`0.8` is fine.

### Keep-here tree (when prose follows immediately)

A `[h]` float often loses to the **following** paragraph: LaTeX defers the figure to the next page and fills the current page with that text, leaving a large empty gap. If the tree must stay between two prose blocks, do **not** use `figure`. Use a non-float with `\captionof{figure}` (`caption` is already in `main.tex`):

```latex
\needspace{N\baselineskip}
\begin{center}
\begin{minipage}{0.8\textwidth}
\dirtree{%
.1 \foldericon\ com.abyssalwatch/.
.2 \foldericon\ persistence/.
.3 \foldericon\ entities/.
.3 \foldericon\ dao/.
}
\captionof{figure}{Short caption describing what the tree shows.}
\label{fig:chapter_topic_packages}
\end{minipage}
\end{center}
```

Use this when:
- Prose after the tree must stay on the same page / immediately below it, or
- You observe the tree pushed to the next page despite visible free space above.

Otherwise prefer the default `figure[h]` template. Do **not** add the `float` package / `[H]` without asking.

Also: do not oversize `\needspace` (e.g. `18\baselineskip` for a 12-line tree). If remaining page space is less than the request, `\needspace` breaks early and creates the same “empty gap then tree on next page” look.

---

## Hard dirtree rules (agents break these often)

1. **Every entry ends with a terminating period.**  
   Folder: `.2 \foldericon\ application/.`  
   File: `.5 \fileicon\ ConfirmKaijuDetectionService.java.`  
   The final `.` is required by `\dirtree`. The `/` on folders is display only (Explorer style).

2. **Depth numbers must be contiguous and correct.**  
   - Root is always `.1`.  
   - Immediate children of `.N` are `.N+1`.  
   - Siblings share the same depth.  
   - Never skip levels (no `.1` then `.3`).  
   - Never put a child at the same depth as its parent.

3. **Always use the icons.**  
   - Folders: `\foldericon\`  
   - Files: `\fileicon\`  
   Keep the space after the macro: `\foldericon\ name/.`

4. **Open `\dirtree` with a comment percent:** `\dirtree{%`  
   Put one entry per line. **No blank lines** inside the tree.

5. **Do not invent packages/macros.**  
   `\dirtree`, `\foldericon`, and `\fileicon` are already defined in `main.tex`. Do not redefine colors or icons. Do not add preamble packages.

6. **Wrap in a minipage; prefer `figure` unless keep-here.**  
   Bare `\dirtree` in body text is not the book style. Default: `figure` + minipage.  
   If following prose steals the page from a `[h]` float, use the keep-here template (`center` + minipage + `\captionof{figure}`) instead.

7. **`\needspace` before the tree.**  
   Rough guide: ~1 baselineskip per tree line, plus a little headroom  
   (3 lines → `5\baselineskip`, 8 lines → `10\baselineskip`, 12 lines → `15\baselineskip`).  
   Prefer slightly tight over oversized; too large forces a premature page break.

---

## Naming and content conventions

| Item | Convention |
| :--- | :--- |
| Root | Prefer `src/` for abstract layouts; `com.abyssalwatch/` when showing a concrete Java base package |
| Package names | lowercase, no spaces; compound names run together (`inboundadapters`, `outboundports`) |
| Trailing slash | Always on folders in the tree (`application/.`) |
| Files | Real-looking names + extension; use Case.md vocabulary (Kaiju, Breach, Mission, …) |
| In prose | Wrap package/file names in `\texttt{}`; escape `_` as `\_` outside the tree if needed |
| Strike-through (moves) | `\foldericon\ \sout{dtos}/.` for a removed/old location |

Package diagrams show **structure**, not dependencies. Dependency arrows and UML type relationships belong in TikZ class diagrams—see [`ClassDiagramSkill.md`](ClassDiagramSkill.md)—not in dirtree figures.

---

## Captions and labels

- Every figure that will be referenced needs a caption and `\label{fig:...}`.
- Inside `figure`: `\caption{...}`. In the keep-here non-float template: `\captionof{figure}{...}` (same numbering / `\ref` behaviour).
- Label form: `fig:<chapter_or_topic>_<what>` (e.g. `fig:2_layered_package_entities_sibling`, `fig:three_layered_packages`).
- Caption describes the **layout idea**, not “A package diagram.”
- Intermediate teaching steps (hexagonal progressive trees) sometimes omit caption/label when never `\ref`'d; **prefer adding them** if the prose might cross-reference later. If the prose says “Figure~\ref{...}”, caption+label are mandatory.

---

## Progressive / evolving trees

When teaching structure step by step (common in hexagonal):
- Repeat the **full** relevant tree each time; do not show only the delta.
- Change one concern per figure (add `domain`, then subpackages, then adapter splits, …).
- Keep sibling order stable across figures unless the text is deliberately reordering.
- Typical top-level order examples in this book:  
  - layered: `presentation`, `application`/`businesslogic`, `persistence`  
  - hexagonal: `application`, `domain`, `inboundadapters`, `outboundadapters`

---

## Files inside packages

Use `\fileicon` only when the pedagogical point needs concrete types (feature folders, “these classes live together”). Example:

```latex
\dirtree{%
.1 \foldericon\ src/.
.2 \foldericon\ application/.
.3 \foldericon\ features/.
.4 \foldericon\ confirmkaijudetection/.
.5 \fileicon\ ConfirmKaijuDetectionInboundPort.java.
.5 \fileicon\ ConfirmKaijuDetectionService.java.
.5 \fileicon\ ConfirmKaijuDetectionOutboundPort.java.
.2 \foldericon\ inboundadapters/.
.2 \foldericon\ outboundadapters/.
}
```

Otherwise prefer folders only — keep trees readable.

---

## Checklist before finishing

- [ ] `\needspace{...}` then (`figure` **or** keep-here `center`) → `minipage` → `\dirtree{%`
- [ ] Every line: `.N \foldericon\` or `.N \fileicon\` … terminating `.`
- [ ] Depths form a valid tree (no skipped levels)
- [ ] Folders end with `/` before the terminating `.`
- [ ] Icons used; no TikZ substitute
- [ ] Caption (`\caption` or `\captionof{figure}`) + `\label{fig:...}` when referenced or when it is a primary illustration
- [ ] If prose follows immediately and placement matters, use keep-here (not `[h]` alone)
- [ ] Side-by-side: `[t]`, `%` after first `\end{minipage}`, `\hfill`
- [ ] Names match surrounding chapter vocabulary / Case.md
- [ ] No new LaTeX packages

---

## Anti-patterns (reject these)

- PlantUML `package` diagrams or TikZ node trees for this job
- Missing terminating `.` on dirtree lines (compile errors / truncated trees)
- Writing `application` without trailing `/`
- Using `.java` folder-style or forgetting `\fileicon` for files
- Putting `\caption` outside the minipage in side-by-side layouts (each pane owns its caption)
- Escaping folder names with `\_` inside dirtree when the book uses plain lowercase compounds
- Showing dependency arrows inside the tree
- Insisting on `figure[h]` when following prose already pushed the tree to the next page — switch to keep-here
- Oversized `\needspace` that page-breaks before a tree that would have fit
