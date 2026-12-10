---
name: chat-tree
description: Turns complex planning, design, brainstorming, or Q&A sessions into a stateful Depth-First Search (DFS) conversation backed by a live visual tree file (*.js). Use when exploring options, decomposing a multi-part problem, running a structured interview, or avoiding massive multi-question chat dumps.
---

# Chat Breakdown Tree (DFS Interview Protocol)

Instead of dumping many questions at once or interleaving parallel topics in a linear chat, maintain a stateful tree in a JavaScript data file (`<topic>-tree.js`) and traverse it **depth-first, one active branch at a time**.

This skill is for **exploration and brainstorming**, not only for organizing a chat into a checklist. Prefer developing ideas with the user—arguments, counter-arguments, alternatives, examples—over rushing a branch to a labeled decision.

## File Setup
1. On the first turn of a session, create `.chat-trees/` at the workspace root if needed, then create `.chat-trees/<topic>-tree.js` if it does not already exist.
2. Tell the user to open `.cursor/skills/chat-tree/chat-tree-viewer.html` and load the tree by entering **only** the filename (e.g. `<topic>-tree.js`) in the viewer's input bar. The viewer always resolves files from `<workspace-root>/.chat-trees/`.
3. Update `.chat-trees/<topic>-tree.js` on **every single turn** before sending your chat reply.
4. **Append, do not rewrite history:** Never edit the `content` (or substantive fields) of an existing node to change what was said. Add a new child node (`kind: "reply"` / `"question"` / `"decision"`) instead. Allowed in-place edits: fixing broken markdown/table syntax, correcting `parentId` when repairing false branching, updating `status` / `activeNodeId` / `updatedAt`, and pruning a premature `decision` by setting `status: "pruned"` (leave its text as a retracted record). If a past node was wrongly rewritten, note the mistake in a new reply rather than inventing a fake restoration.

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
      status: "settled",     // "active" | "open" | "settled" | "pruned"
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

* **Sequence (vertical chain):** Reply, clarification, argument, recommendation, or confirmation on the *same* open question → attach as the **only** child of the latest node in that thread (`2.4` → `2.4.1` → `2.4.1.1` … or `4` → `4.1` → `4.1.1`). Never attach several back-and-forth turns as siblings of the question node; that falsely looks like branching.
* **Branch (horizontal siblings):** New independent questions, forked options that need their own threads, or tangents that should not block each other → multiple children of the same `parentId` (`2` → `2.3`, `2.4`, `2.5`). The viewer shifts sibling branches to the right.
* **IDs must match parentage:** The child of `4.1` is `4.1.1`, `4.1.2`, … — **not** `4.2`. Reserve `4.2` for a **sibling** of `4.1` (both parented by `4`). Wrong IDs confuse the viewer even when `parentId` is correct.
* **Settled chains end at the decision:** After a question is closed, the vertical thread is question → replies → terminal `kind: "decision"`. Do not leave `status: "active"` (or `activeNodeId`) on anything under that settled chain. Do not append further exploratory messages under a settled question; reopen or fork a new sibling if more work appears.
* **Default to sequence.** Branch only when you could usefully discuss the children in either order (or park one while working another). If turn B only makes sense after turn A on the same decision, it is a sequence.
* **One decision theme per active question node:** If a *single message* packs several independent choices (naming pair vs section title vs cross-chapter rename, etc.), **fork** those choices into sibling question nodes—not each chat reply under one question. A long brainstorm that mixes topics is a signal to split *topics*, not to fan out every utterance as a sibling.
* **Numbered options and sub-questions:** In node `content` and in the chat reply, label every selectable option and every concrete sub-question with a stable ID the user can cite. Prefer tables or lists with explicit IDs over unlabeled prose alternatives.
  * Within one node, use **Q1 / Q2 / …** for distinct sub-questions.
  * Options under each Qi are just **A, B, C…** (not `Q1-A`, not `2.5-B`). The question prefix is implied by context. Acceptance shorthand: `Q1: B. Q2: A`.
* **Recommendations:** When options compete, give a recommendation with short arguments—**primary** and, if useful, **secondary**—unless the user asks for a neutral list only. Do not treat a recommendation as a settled decision. If a node has **Q1 / Q2 / …**, put each recommendation **directly under that question** (never one combined block at the bottom).
* **One question per card (soft rule):** Prefer a single **Q1** per question-node. Think twice before packing Q1+Q2 into one card. If you need a horizontal rule to separate questions, that is a smell—usually fork into sibling nodes (or sequential question nodes) instead. Two tightly coupled sub-questions in one card are allowed only when acceptance is naturally one reply (`Q1: C. Q2: A`) and each has its own options + recommendation underneath.
* **Node Titles:** Include a short `title` (3 to 6 words) on every node so the viewer renders a clear header above the full Markdown `content`.

## Traversal Rules (Strict)
1. **Initial Decomposition:** On the user's initial prompt, create `root` and decompose the problem into 2–5 non-overlapping top-level child questions (`1`, `2`, `3`...). Set `1` to `status: "active"` (and `activeNodeId: "1"`), and leave siblings as `status: "open"`. In chat, discuss **only** node `1`.
2. **One Active Thread Only:** Never ask questions across multiple open branches in the same response. Keep the chat strictly scoped to `activeNodeId`. The viewer highlights `activeNodeId` as ACTIVE even if that node's `status` is `"settled"`—so `activeNodeId` must always be a node with `status: "active"`, or `null` when the tree is complete.
3. **Sequential open paths:** Among siblings (and in DFS order generally), finish earlier `"open"` nodes before activating a later sibling. Do not leave `2.1` as `"open"` while jumping ahead to make `2.3` `"active"`. When forking a long reply into new children, first close or settle the prior reply/brainstorm node (`"settled"` if it is historical input, or keep it `"active"` until addressed)—only then activate the first new fork child.
4. **Sub-questions & Tangents:**
   * If resolving the active node requires sub-questions, spawn them as children (`1.1`, `1.2`), activate `1.1`, and focus only on `1.1`.
   * If the user introduces an ad-hoc question or asks to jump to another ID (e.g., *"let's look at 3"* or *"what about X?"*), set the current node back to `"open"`, create/activate the requested node, and follow the user.
5. **Exploration Before Settlement:**
   * Treat the active branch as open exploration until you and the user **fully agree**.
   * If the user asks for your preference, arguments, doubts, or alternatives—or uses hedging language (*maybe*, *open to arguments*, *not sure*, *perhaps*)—**do not** emit a `kind: "decision"` node yet. Stay on the branch: give a real opinion, weigh trade-offs, ask a sharper follow-up, and keep `status: "active"` (or continue with `kind: "reply"` / `kind: "question"` children).
   * Summarizing the user's lean as if it were a final decision is a protocol failure. A leaning is not agreement.
   * Only when mutual agreement is explicit (user confirms, or clearly accepts a proposed close) append a terminal `kind: "decision"` with `status: "settled"`, and mark **every** node on that closed chain `"settled"` (the question, intermediate replies, and the decision)—not only the decision leaf.
   * If a decision was recorded too early, **reopen** the branch: set the premature decision to `"pruned"`, restore the branch question/replies to `"open"` or `"active"`, and resume exploration.
6. **Settlement & Pruning (after real agreement only):**
   * Check all remaining `"open"` nodes: if a settled decision makes another branch redundant or irrelevant, set that branch's status to `"pruned"`.
   * Automatically advance `activeNodeId` to the next `"open"` node in **depth-first / sequential** order (earlier siblings before later ones; children before the next uncle).
7. **Completion:** When no `"open"` / `"active"` work remains, set `activeNodeId` to `null`, summarize all `kind: "decision"` leaf nodes, and offer to generate the final spec, ADR, or implementation plan. Do not treat "all questions asked once" as completion if any branch still has unresolved disagreement.
