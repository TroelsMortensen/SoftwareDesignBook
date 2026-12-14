---
name: chat-tree
description: Turns complex planning, design, brainstorming, or Q&A sessions into a stateful Depth-First Search (DFS) conversation backed by a live visual tree file (*.js). Use when exploring options, decomposing a multi-part problem, running a structured interview, or avoiding massive multi-question chat dumps.
---

# Chat Breakdown Tree (DFS Interview Protocol)

Instead of dumping many questions at once or interleaving parallel topics in a linear chat, maintain a stateful tree in a JavaScript data file (`<topic>-tree.js`) and traverse it **depth-first, one active branch at a time**.

This skill is for **exploration and brainstorming**, not only for organizing a chat into a checklist. Prefer developing ideas with the user—arguments, counter-arguments, alternatives, examples—over rushing a branch to a labeled decision.

## Chat vs Tree (Minimize Duplication)
The tree file is the **source of truth** for questions, options, arguments, and decisions. The linear chat is only a **pointer**.

1. Put full content (tables, options, recommendations, rationales) in the active node's `content` — **not** repeated in chat.
2. Chat replies stay **minimal**: active node id + title, at most one short cue (e.g. "reply Q1"), and any meta/process note that does not belong in the tree. Do **not** restate option tables, recommendations, or long prose already in the node.
3. Exception — **first turn only**: tell the user to open the viewer and which filename to load; after that, assume they use the viewer.
4. Still label options with stable IDs **in the tree**; the user cites them in chat (`Q1: B`). Chat need not list the options again.

## File Setup
1. On the first turn of a session, create `.chat-trees/` at the workspace root if needed, then create `.chat-trees/<topic>-tree.js` if it does not already exist.
2. Tell the user to open `.cursor/skills/chat-tree/chat-tree-viewer.html` and load the tree by entering **only** the filename (e.g. `<topic>-tree.js`) in the viewer's input bar. The viewer always resolves files from `<workspace-root>/.chat-trees/`.
3. Update `.chat-trees/<topic>-tree.js` on **every single turn** before sending your chat reply.
4. **Append, do not rewrite history:** Never edit the `content` (or substantive fields) of an existing node to change what was said. Add a new child node (`kind: "reply"` / `"question"` / `"decision"`) instead. Allowed in-place edits: fixing broken markdown/table syntax, correcting `parentId` when repairing false branching, updating `status` / `activeNodeId` / `updatedAt`, and pruning a premature `decision` by setting `status: "pruned"` (leave its text as a retracted record). If a past node was wrongly rewritten, note the mistake in a new reply rather than inventing a fake restoration.
5. **Placeholders stay placeholders:** A short parked header (e.g. “Flesh Beyond: which topics, order, how deep”) is still **history**. When that node becomes active, **do not** replace its `content` with a long multi-question card. Leave the header as written. Unfold work underneath:
   * Optional: one child `kind: "reply"` (or short `kind: "question"`) that elaborates context, inventories, constraints.
   * Then spawn **sibling** `kind: "question"` children for each independent choice (structure vs topic set vs ORM posture, etc.) — one decision theme per child (see modeling rules). Activate the first sibling only; leave the rest `"open"`.
   * Wrong: activate `5.7` and rewrite it into Q1/Q2/Q3 in one bloated node. Right: keep `5.7` text; add `5.7.1` (elaboration) then `5.7.2` / `5.7.3` / `5.7.4` as sibling questions (or hang those siblings off the elaboration/`decision` that justified them, per lineage rules).

## Data Schema (`<topic>-tree.js`)
Write valid JavaScript assigning `window.TREE_DATA`. Store `content` as **Markdown** (supporting lists, tables, code blocks, and `mermaid` blocks), and properly escape backslashes, quotes, and newlines inside JS strings so code blocks never break the script.

```javascript
window.TREE_DATA = {
  title: "Short Topic Title",
  updatedAt: "2026-12-07T08:40:00Z",
  activeNodeId: "1",
  nodes: [
    {
      id: "root",
      parentId: null,
      author: "user",        // "user" | "ai"
      kind: "prompt",        // "prompt" | "question" | "reply" | "decision"
      status: "settled",     // "active" | "trail" | "open" | "settled" | "pruned"
      title: "Initial Prompt",
      content: "Full initial prompt in **Markdown**..."
    },
    {
      id: "1",
      parentId: "root",
      author: "ai",
      kind: "question",
      status: "active",
      title: "First Branch Header",
      content: "Focused question in **Markdown**, with lists, code, or diagrams as needed..."
    }
  ]
};
```

## Tree Modeling Rules (Vertical Replies vs. Horizontal Branches)

**Litmus test:** Is this message *answering / continuing* the previous message on the same point, or is it a *new* idea, concept, question, or discussion point that can proceed independently?

* **Sequence (vertical chain):** Reply, clarification, argument, recommendation, or confirmation on the *same* open question → attach as the **only** child of the latest node in that thread via `parentId`. **Numbering:** increment the **last** id segment at the current thread depth (`2` → `2.1` → `2.2` → `2.3`, or under a fork `2.4` → `2.4.1` → `2.4.2` → `2.4.3`). Do **not** deepen the id on every turn (`2.1` → `2.1.1` → `2.1.1.1` …) — that looks like accidental branching and fights the viewer. Never attach several back-and-forth turns as **siblings of the same parent** (e.g. three replies all with `parentId: "2"`); that falsely looks like branching. Sequence = chain of `parentId`s; branch = shared `parentId`.
* **Branch (horizontal siblings):** New independent questions, forked options that need their own threads, or tangents that should not block each other → multiple children of the **same** `parentId` (`2` → `2.3`, `2.4`, `2.5`). The viewer shifts sibling branches to the right. Deepen the id **only** when opening such a fork or a true sub-question (`2.4` gets children `2.4.1`, `2.4.2`).
* **IDs follow the sequence/branch rules above; `parentId` is authoritative for structure:** Along a sequence, ids increment (`2.4.1` → `2.4.2`) while each node’s `parentId` points at the previous node. Among true siblings, ids share a prefix and the **same** `parentId` (`2.4.1` and `2.4.2` both parented by `2.4`). Do not assign a sibling-shaped id to a sequential child of a deeper node (e.g. id `2.1.1.2` with `parentId: "2.1.1.1"` is wrong — that sequential child is `2.1.2` if the thread is incrementing under `2.1`, or `2.1.1.1` only if you intentionally deepened for a fork).
* **Settled chains end at the decision:** After a question is closed, the vertical thread is question → replies → terminal `kind: "decision"` (all `"settled"`). Do not leave `status: "active"` on that closed Q→reply chain. Do **not** continue debating the same question under it; reopen (prune premature decision) or fork if the topic must resume.
* **Lineage: follow-up work hangs off the decision that created it (not off `root`):** The point of the tree is that from any node you can walk `parentId` upward and read the discussion that led there.
  * **Do not** attach newly identified work as a new child of `root` mid-session (except the initial decomposition below). That severs history.
  * **Do not** pre-create a parking lot of future questions (`5.1`…`5.8`) under a shell node at session start. Spawn them when prior work actually commits to needing them.
  * When a `decision` implies more work (section deep-dives, forked sub-questions, implementation tasks), spawn those questions as **children of that decision node** (siblings of each other). Example: decision `4.2` may have children `4.2.1` (active), `4.2.2` (open), `4.2.3` (open) while `4.2` itself stays `"settled"`. A settled node **may** have open/active children — that means “this conclusion gave rise to these next questions.”
  * Number spawned follow-ups as children of the decision (`4.2.1`, `4.2.2`, …), not as new top-level `5`, `6` under `root`.
* **Default to sequence.** Branch only when you could usefully discuss the children in either order (or park one while working another). If turn B only makes sense after turn A on the same decision, it is a sequence.
* **One decision theme per active question node:** If a *single message* packs several independent choices (naming pair vs section title vs cross-chapter rename, structure vs topic inventory vs ORM posture, etc.), **fork** those choices into sibling question nodes—not each chat reply under one question, and **not** by rewriting a parent placeholder into a mega-card. A long brainstorm that mixes topics is a signal to split *topics*, not to fan out every utterance as a sibling of the wrong parent.
* **Numbered options and sub-questions:** In node `content`, label every selectable option with a stable ID the user can cite. Prefer tables or lists with explicit IDs over unlabeled prose alternatives. Do not re-list those options in chat (see **Chat vs Tree**).
  * Prefer **one selectable question per question-node** (options **A, B, C…** under that single Q).
  * **Q1 / Q2 / … inside one card** is a last resort for tightly coupled choices that the user will naturally answer in one breath (`Q1: C. Q2: A`). If you catch yourself drafting Q1–Q3 that could be discussed in either order, **stop and fork siblings** instead.
  * Options under each Qi are just **A, B, C…** (not `Q1-A`, not `2.5-B`). The question prefix is implied by context.
* **Recommendations:** When options compete, give a recommendation with short arguments—**primary** and, if useful, **secondary**—unless the user asks for a neutral list only. Do not treat a recommendation as a settled decision. Put the recommendation **on that question node** (or directly under its Qi if the rare multi-Q card is used)—never one combined rec block for several independent forks.
* **One question per card (hard preference):** Default to a single decision theme per question-node. A horizontal rule separating questions is a smell — fork sibling nodes. Packing Q1+Q2 is allowed only when acceptance is naturally one reply and the options are not useful independently (see above).
* **Node Titles:** Include a short `title` (3 to 6 words) on every node so the viewer renders a clear header above the full Markdown `content`.

## Traversal Rules (Strict)
1. **Initial Decomposition:** On the user's initial prompt, create `root` and decompose into **only the questions you can usefully ask now** — typically 2–5 non-overlapping top-level children (`1`, `2`, `3`...). Set `1` to `status: "active"` (`activeNodeId: "1"`); leave those siblings `"open"`. **Do not** invent placeholder children for later phases (per-section outlines, “then we will…”) as empty `open` nodes under `root` or under a shell parent. Name later phases in the prompt/`root` content if needed; **spawn** their question nodes when a settled decision says it is time (as children of that decision). In chat, discuss **only** the active node.
2. **One Active Thread Only:** Never ask questions across multiple open branches in the same response. Keep the chat strictly scoped to `activeNodeId`. The viewer treats **both** `id === activeNodeId` **and** `status === "active"` as ACTIVE—so **at most one** node in the whole tree may have `status: "active"`, and it must be the same node as `activeNodeId` (or `activeNodeId` is `null` when the tree is complete).
3. **Status meanings:**
   * `"active"` — the single frontier node (`activeNodeId`); only one in the tree.
   * `"trail"` — ancestors on the live path down to the parent of `"active"` (including **settled** ancestors when the frontier is a follow-up child of a decision). Shows which lineage is in progress without marking parked work `"open"`.
   * `"open"` — work **not yet started** (parked siblings / unstarted forks). **Never** use `"open"` for ancestors of `"active"`.
   * `"settled"` / `"pruned"` — closed or discarded. A `"settled"` decision may still have `"open"` / `"active"` / `"trail"` **children** (spawned follow-ups).
4. **Status hygiene on the live path:**
   * **Leaf (`activeNodeId`):** `status: "active"` (exactly one).
   * **Ancestors of the frontier:** `"trail"`. That includes a **settled decision** that spawned the active follow-up (live path goes through it). When the frontier leaves that subtree, set those decision ancestors back to `"settled"`.
   * Unstarted sibling forks: `"open"`.
   * Never a second `"active"` node.
5. **Sequential open paths:** Among siblings (and in DFS order generally), finish earlier pending siblings before activating a later sibling. Do not leave sibling `2.1` unresolved while jumping ahead to make `2.3` `"active"`. A `"trail"` ancestor of `activeNodeId` is not pending work. When forking into **sibling** children, set the fork parent to `"trail"`, activate the first child only; leave unstarted sibling forks `"open"`.
6. **Sub-questions & Tangents:**
   * If resolving the active node requires sub-questions, **append** children — never rewrite the active node’s `content` into those questions. Typical pattern for a short header: elaboration child, then sibling question children for each independent decision. Set the parent to `"trail"`, activate the first new question only, leave sibling questions `"open"`.
   * If the user jumps to another ID, set the old frontier (and its `"trail"` ancestors) back to `"open"` if that whole branch is parked unfinished, create/activate the requested node, and rebuild `"trail"` on the new path.
7. **Exploration Before Settlement:**
   * Treat the active branch as open exploration until you and the user **fully agree**.
   * If the user asks for your preference, arguments, doubts, or alternatives—or uses hedging language (*maybe*, *open to arguments*, *not sure*, *perhaps*)—**do not** emit a `kind: "decision"` node yet. Stay on the branch: give a real opinion, weigh trade-offs, ask a sharper follow-up, and keep **only** the frontier `"active"` (ancestors `"trail"`; continue with `kind: "reply"` / `kind: "question"` children).
   * Summarizing the user's lean as if it were a final decision is a protocol failure. A leaning is not agreement.
   * Only when mutual agreement is explicit (user confirms, or clearly accepts a proposed close) append a terminal `kind: "decision"` with `status: "settled"`, and mark **every** node on the closed Q→reply→decision chain `"settled"`.
   * **Spawn follow-ups on the decision:** If that decision commits to further questions, create them **now** as children of the decision (`status: "open"`, first one `"active"`). Do not park them under `root`. The decision node stays `"settled"` while its children are worked.
   * If a decision was recorded too early, **reopen** the branch: set the premature decision to `"pruned"`, restore the branch question/replies to `"trail"` / `"active"` as appropriate, and resume exploration.
8. **Settlement & Pruning (after real agreement only):**
   * Check all remaining `"open"` nodes: if a settled decision makes another branch redundant or irrelevant, set that branch's status to `"pruned"`.
   * Advance `activeNodeId` in DFS order: **prefer open/active children of the decision just written**, then earlier pending siblings, then the next `"open"` uncle. Set the chosen node `"active"`; rebuild `"trail"` on its ancestors (**`"trail"` may include settled ancestors**, including a settled decision parent — meaning “live path passes through this concluded node”).
9. **Completion:** When no `"open"` / `"active"` work remains (settled decisions may remain as parents of settled children), set `activeNodeId` to `null`, summarize all `kind: "decision"` leaf outcomes, and offer to generate the final spec, ADR, or implementation plan. Do not treat "all questions asked once" as completion if any branch still has unresolved disagreement.
