# Class Diagram Skill (TikZ UML)

Use this skill whenever the user asks for a **UML class diagram**, **interface/class structure figure**, **implements/associates diagram**, or a **pattern participants** class view in LaTeX book chapters.

**Do** use TikZ with `rectangle split` UML-style compartments (as in the DAO chapter).  
**Do not** use `\dirtree` for this job (that is [`PackageDiagramSkill.md`](PackageDiagramSkill.md)).  
**Do not** invent a second visual language (PlantUML class diagrams are allowed only if the user explicitly asks for PlantUML).

Reference implementations live in  
[`parts/design-patterns/data-access-object/data-access-object-pattern.tex`](../parts/design-patterns/data-access-object/data-access-object-pattern.tex)  
(`fig:dao_interface`, `fig:dao_implementation`, `fig:dao_service`, `fig:dao_abyssal_structure`).

Colors: [`DiagramColors.md`](DiagramColors.md). Domain names: [`Case.md`](Case.md).

---

## When to apply

- Showing a pattern’s types: interface, implementation, caller, entity
- Progressive teaching: generic shape first, then the same shape renamed to Abyssal Watch
- Highlighting relationships: realization (implements), association (uses), dependency
- Empty “name only” classes when fields/methods belong in code listings, not the figure

Use a **package tree** instead when the point is folder layout. Use **PlantUML / sequence / flow** when the point is runtime behaviour, not static type structure.

---

## Libraries (load near the figure or chapter)

`main.tex` already has `arrows.meta`, `shapes.multipart`, `shapes.geometric`, and `calc`. Class diagrams also need **`positioning`** for `below=… of …` / `right=… of …`.

```latex
\usetikzlibrary{arrows.meta, positioning, calc,
    shapes.multipart, shapes.geometric}
```

Put this once near the first class diagram in the chapter (or immediately above the figure). Do **not** add new packages to the preamble without asking.

---

## Canonical styles (copy into the `tikzpicture` options)

Reuse these names so diagrams stay consistent across chapters.

```latex
\begin{tikzpicture}[
    umlinterface/.style={
        rectangle split,
        rectangle split parts=2,
        rectangle split part align={center, left},
        draw,
        thick,
        fill=white,
        text width=6cm,
        inner sep=7pt,
        font=\sffamily\small
    },
    umlclass/.style={
        rectangle split,
        rectangle split parts=3,
        rectangle split part align={center, left, left},
        draw,
        thick,
        fill=white,
        text width=6cm,
        inner xsep=-29pt,
        inner ysep=3pt,
        font=\sffamily\small
    },
    umlservice/.style={
        rectangle split,
        rectangle split parts=3,
        rectangle split part align={center, left, left},
        draw,
        thick,
        fill=red!25,
        text width=4.4cm,
        inner xsep=-18.5pt,
        inner ysep=2.5pt,
        font=\sffamily\small
    },
    umlentity/.style={
        rectangle split,
        rectangle split parts=3,
        rectangle split part align={center, left, left},
        draw,
        thick,
        fill=green!30,
        text width=3.4cm,
        inner xsep=-12pt,
        inner ysep=2.5pt,
        font=\sffamily\small
    },
    umldb/.style={
        cylinder,
        shape border rotate=90,
        aspect=0.25,
        draw,
        thick,
        fill=white,
        minimum width=1.4cm,
        minimum height=1.2cm,
        font=\sffamily\small\bfseries
    },
    implements/.style={
        dashed,
        thick,
        -{Triangle[open, length=8pt, width=7pt]}
    },
    associates/.style={
        thick,
        -{Straight Barb[length=7pt, width=6pt]}
    },
    depends/.style={
        dashed,
        thick,
        -{Straight Barb[length=7pt, width=6pt]}
    }
]
```

### Style roles

| Style | Meaning | Compartments |
| :--- | :--- | :--- |
| `umlinterface` | UML interface | 2: name (+ `<<interface>>`) / operations |
| `umlclass` | Ordinary class / adapter | 3: name / attributes / operations |
| `umlservice` | Application / business caller | 3; fill `red!25` (business logic) |
| `umlentity` | Table-shaped / domain data type | 3; fill `green!30` (entities) |
| `umldb` | Database (optional) | cylinder; label e.g. `DB` |

Optional variants:
- `umlinterface narrow` — same as `umlinterface` with smaller `text width` for a thin contract beside a fat one.
- Persistence-colored adapters: `fill=blue!25` or `teal!30` when you need to stress layer/infrastructure (see DiagramColors). Default JDBC/impl boxes in the DAO chapter stay **white**.

Tune `text width` and `inner xsep` per diagram so empty compartments still look balanced. Negative `inner xsep` is intentional for three-part boxes in this book; copy values from a nearby working figure rather than inventing new ones.

---

## Node content conventions

### Interface (operations matter)

```latex
\node[umlinterface] (dao) {
    {\centering\textbf{<<interface>>}\par\textbf{ScoutVesselDao}\par}
    \nodepart{second}
    \textit{+ findById(id : String) : Optional<ScoutVesselEntity>}\\
    \textit{+ create(entity : ScoutVesselEntity) : String}\\
    \textit{+ update(entity : ScoutVesselEntity) : void}\\
    \textit{+ deleteById(id : String) : void}
};
```

Rules:
- Stereotype on its own centered line: `\textbf{<<interface>>}`.
- Type name bold, centered, on the next line.
- Operations in the second part, `\textit`, UML visibility `+`, one method per `\\` line.
- Signature form: `name(param : Type) : ReturnType` (spaces around `:`).
- Prefer book vocabulary and real types from the chapter (`String`, `Optional<…>`, entity names from Case.md).
- Long signatures: break inside the node across lines (as in `fig:dao_abyssal_structure`); use `\footnotesize` on wide interfaces if needed.

### Empty class / impl / entity (structure only)

When the figure is about relationships, leave attributes and operations blank with `\strut`:

```latex
\node[umlclass, below=1.25cm of dao] (daoimpl) {
    {\centering\textbf{JdbcScoutVesselDao}\par}
    \nodepart{second}
    \strut
    \nodepart{third}
    \strut
};
```

Do **not** duplicate full field lists that already appear in `ridercode` listings unless the pedagogical point is the attributes themselves.

### Database

```latex
\node[umldb, below=1.5cm of
    $(leftImpl.south)!0.5!(rightImpl.south)$] (db) {DB};
```

---

## Relationships (draw direction matters)

| Relationship | Style | Draw | Arrow meaning |
| :--- | :--- | :--- | :--- |
| Realization / implements | `implements` | **from impl → interface** (impl below, arrow up) | dashed, open triangle (`Triangle[open]`) toward interface |
| Association / uses | `associates` | **from caller → interface** | solid shaft, filled `Straight Barb` toward the used type |
| Dependency | `depends` | **from dependent → depended-on** (e.g. DAO → entity, JDBC → DB) | dashed shaft, filled `Straight Barb` toward the depended-on type |

```latex
\draw[implements] (daoimpl.north) -- (dao.south);
\draw[associates] (service.south) -- (dao.north);
\draw[depends] (dao.west) -- (entity.east);
\draw[depends] (daoimpl.south) -- (db.north);
```

Anchor tips: use `.north` / `.south` / `.west` / `.east` or corners (`.south west`) when one service fans out to two interfaces. For midpoints between two nodes, use `calc`: `$(a.south)!0.5!(b.south)$`.

---

## Canonical figure templates

### 1) Interface only

```latex
\begin{figure}[htbp]
    \centering
    \begin{tikzpicture}[
        % umlinterface style…
    ]
    \node[umlinterface] (iface) {
        {\centering\textbf{<<interface>>}\par\textbf{DAO}\par}
        \nodepart{second}
        \textit{+ findById(id : ID) : T}\\
        \textit{+ create(entity : T) : ID}\\
        \textit{+ update(entity : T) : void}\\
        \textit{+ deleteById(id : ID) : void}
    };
    \end{tikzpicture}
    \caption{Short caption: what the interface is for.}
    \label{fig:chapter_topic_interface}
\end{figure}
```

### 2) Interface + empty implementation

```latex
\begin{figure}[htbp]
    \centering
    \begin{tikzpicture}[
        % umlinterface, umlclass, implements…
    ]
    \node[umlinterface] (iface) { /* … */ };

    \node[umlclass, below=1.25cm of iface] (impl) {
        {\centering\textbf{DaoImpl}\par}
        \nodepart{second}
        \strut
        \nodepart{third}
        \strut
    };

    \draw[implements] (impl.north) -- (iface.south);
    \end{tikzpicture}
    \caption{Implementation left empty when details belong in listings.}
    \label{fig:chapter_topic_implementation}
\end{figure}
```

### 3) Service + two DAOs + impls + DB (generic pattern)

Same skeleton as `fig:dao_service`: two interface columns, impl under each, `DB` centered below, one or two services above. Copy spacing from that figure (`right=2cm`, `below=1.25cm`, `above=2cm`).

### 4) Concrete Abyssal rename (wide figure)

Same skeleton as (3), with Case.md names, optional side `umlentity` nodes, and scale to page width:

```latex
\begin{figure}[htbp]
    \centering
    \resizebox{\textwidth}{!}{%
    \begin{tikzpicture}[ /* styles */ ]
        % … nodes and draws …
    \end{tikzpicture}%
    }
    \caption{Concrete caption naming the use case (e.g. UC-07).}
    \label{fig:chapter_topic_abyssal}
\end{figure}
```

Notes:
- `%` immediately after `\begin{tikzpicture}`’s closing content / before `\end{tikzpicture}%` avoids stray space inside `\resizebox`.
- Prefer `\resizebox{\textwidth}{!}` when entities sit beside interfaces; otherwise keep natural size if it already fits.
- Progressive teaching: show the **generic** figure first, then a **renamed** copy; say so in prose (“same shape as Figure~\ref{…}”).

---

## Layout heuristics

1. **Interfaces in a row; implementations directly underneath** their interface (`below=1.1cm`–`1.25cm of …`).
2. **Callers above** the interfaces they use.
3. **Entities beside** their interface (dependency) or omit them if the listing already owns the data shape.
4. **DB below** the implementations, centered with `calc` midpoint when there are two columns.
5. Keep column gaps ~`1.6cm`–`2cm`. If the figure overflows, shrink `text width`, use `\footnotesize`, drop a second service, or `\resizebox`.
6. Route edges so they do not cross through unrelated compartments; use corner anchors or a short `++(dx,0) |-` dog-leg when needed.

---

## Captions and labels

- Every referenced figure needs `\caption{…}` and `\label{fig:…}`.
- Label form: `fig:<chapter_or_topic>_<what>` (e.g. `fig:dao_abyssal_structure`).
- Caption states the **teaching point** (who uses whom, what was left empty and why)—not “A class diagram.”
- In prose: `Figure~\ref{fig:…}`; wrap type names in `\texttt{}`.

---

## Naming

| Item | Convention |
| :--- | :--- |
| Interfaces | PascalCase capability + role (`ScoutVesselDao`) |
| Implementations | Technology prefix + interface idea (`JdbcScoutVesselDao`) |
| Services | Use-case / entity service (`ScoutVesselService`) |
| Entities | `…Entity` when table-shaped persistence types |
| Node ids | camelCase short ids (`vesselDao`, `vesselJdbc`) |
| Generics in abstract figures | `T`, `ID`, `T1` / `ID1` for multi-column demos |

---

## Checklist before finishing

- [ ] `\usetikzlibrary{… positioning …}` available in the chapter
- [ ] Styles: `umlinterface` / `umlclass` (+ service/entity/db as needed)
- [ ] Arrow styles: `implements`, `associates`, `depends` with correct direction
- [ ] Empty compartments use `\strut`, not blank nothing (keeps box height)
- [ ] Interface operations use `\textit{+ …}` UML form
- [ ] Colors match DiagramColors when fill is used (service red, entity green)
- [ ] Names match Case.md / surrounding listings
- [ ] `\caption` + `\label{fig:…}`; prose references the label if it teaches off the figure
- [ ] Wide concrete diagrams: `\resizebox{\textwidth}{!}{…}` when needed
- [ ] No new preamble packages; no dirtree substitute for class structure

---

## Anti-patterns (reject these)

- PlantUML or ASCII art when the user asked for a book class diagram (unless they named PlantUML)
- `\dirtree` for types and relationships
- Drawing **implements** from interface down to class (wrong direction / wrong arrow)
- Solid triangle for realization (this book uses **open** `Triangle`, dashed shaft)
- Using TikZ `->` for association or dependency (this book uses **`Straight Barb[length=7pt, width=6pt]`**, not the default arrow tip)
- Open / hollow tips on `associates` or `depends` (only `implements` uses an open triangle)
- Crowding full attribute lists into overview figures that only need empty boxes
- Hard-coding absolute coordinates when `positioning` + `calc` would keep the figure editable
- Forgetting `positioning` then wondering why `below=1cm of x` fails
- Inventing stereotype spelling other than `<<interface>>`
- Adding TikZ packages to `main.tex` without asking
