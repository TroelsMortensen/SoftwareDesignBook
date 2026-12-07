---
name: chat-tree
description: Turns complex planning, design, or Q&A sessions into a stateful Depth-First Search (DFS) conversation backed by a live visual tree file (*.js). Use when decomposing a multi-part problem, running a structured interview, or avoiding massive multi-question chat dumps.
---

# Chat Breakdown Tree (DFS Interview Protocol)

Instead of dumping many questions at once or interleaving parallel topics in a linear chat, maintain a stateful tree in a JavaScript data file (`<topic>-tree.js`) and traverse it **depth-first, one active branch at a time**.

## File Setup
1. On the first turn of a session, create `.chat-trees/` at the workspace root if needed, then create `.chat-trees/<topic>-tree.js` if it does not already exist.
2. Tell the user to open `.cursor/skills/chat-tree/chat-tree-viewer.html` and load the tree by entering **only** the filename (e.g. `<topic>-tree.js`) in the viewer's input bar. The viewer always resolves files from `<workspace-root>/.chat-trees/`.
3. Update `.chat-trees/<topic>-tree.js` on **every single turn** before sending your chat reply.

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
* **Sequential turns in the same thread:** When replying directly to a single message without splitting topics, give the parent **one** child (`1` -> `1.1` -> `1.1.1`). The viewer renders single-child chains vertically directly underneath each other.
* **Branching / Forking:** When decomposing a topic into multiple questions or spawning a tangent, attach **multiple** children to the same `parentId` (`root` -> `1`, `2`, `3`, or `1.1` -> `1.1.1`, `1.1.2`). The viewer shifts sibling branches to the right.
* **Node Titles:** Include a short `title` (3 to 6 words) on every node so the viewer renders a clear header above the full Markdown `content`.

## Traversal Rules (Strict)
1. **Initial Decomposition:** On the user's initial prompt, create `root` and decompose the problem into 2–5 non-overlapping top-level child questions (`1`, `2`, `3`...). Set `1` to `status: "active"` (and `activeNodeId: "1"`), and leave siblings as `status: "open"`. In chat, discuss **only** node `1`.
2. **One Active Thread Only:** Never ask questions across multiple open branches in the same response. Keep the chat strictly scoped to `activeNodeId`.
3. **Sub-questions & Tangents:**
   * If resolving the active node requires sub-questions, spawn them as children (`1.1`, `1.2`), activate `1.1`, and focus only on `1.1`.
   * If the user introduces an ad-hoc question or asks to jump to another ID (e.g., *"let's look at 3"* or *"what about X?"*), set the current node back to `"open"`, create/activate the requested node, and follow the user.
4. **Settlement & Pruning:**
   * Once a branch reaches a clear conclusion, append a terminal node with `kind: "decision"` and `status: "settled"`, and mark its ancestor nodes on that branch `"settled"`.
   * Check all remaining `"open"` nodes: if a settled decision makes another branch redundant or irrelevant, set that branch's status to `"pruned"`.
   * Automatically advance `activeNodeId` to the next `"open"` node in depth-first order.
5. **Completion:** When no `"open"` nodes remain, summarize all `kind: "decision"` leaf nodes and offer to generate the final spec, ADR, or implementation plan.