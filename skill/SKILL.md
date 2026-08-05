---
name: stretch
description: Turn any dense content — article, paper, PR/diff, codebase, notes, transcript, report — into an interactive artifact with navigable abstraction levels (global slider + per-section expand). Use when the user wants to understand or verify something without reading the whole thing. Triggers: "stretch this", "abstraction levels", "help me understand this without reading it all", "review this PR in levels".
---

# Stretch — abstraction levels for anything

Named after Ted Nelson's **StretchText** (1967). The thesis: comprehension and
verification don't have to happen at the densest layer. Each level is a
**projection of the source** — never an independent text — and every claim
anchors back to where it came from.

## Flow

### 1. Ingest (pick the parser by source type)

| Source | How |
|---|---|
| Article / URL | fetch the page |
| Paper (arXiv etc.) | fetch HTML version; keep section anchors (#S1…) |
| PR / branch | `gh pr diff` / `git diff` + description |
| Local file (md/pdf/code) | read it |
| Pasted text / transcript | use directly |
| Folder / vault | read the relevant files; each file or heading = a section |

### 2. Analyze BEFORE generating — three decisions

**a) Nature of the content** → determines representation (see
`references/representations.md`):
- Narrative / argument → condensed text (keywords → thesis → prose).
- **Comparable items** → the Airbnb rule: 2 items = side by side; dozens =
  table; hundreds = chart. The top level is NOT text.
- Flow / architecture / process → mermaid diagram at the top level.
- Changes (PR/diff) → top = intent + list of decisions; bottom = the diff.

**b) How many levels**: default **3**, maximum **5**.
Each level must answer a different reader question:
1. *Is this worth my time?* (essence)
2. *What's the structure / argument?* (map)
3. *What's the reasoning?* (dense summary)
4. *Where's the evidence?* (data, quotes)
5. *Raw source* (final verification)

If you can't name the question a level answers, the level doesn't exist.

**c) Dramatic difference**: adjacent levels must look nothing alike.
Top level = keywords or a visual, never full sentences. If two levels read
similarly, the artifact failed.

### 3. Generate the projections

- Segment the source into sections (headings / topics / files of a diff).
- Generate each level **from the source**, not from the previous level
  (avoids compounding distortion).
- Every section keeps an **anchor to the raw source**: the deepest level is
  the original excerpt, or a direct link (paper section, diff line).
- Never fabricate: if a level asserts it, it must be locatable in the source.

### 4. Assemble the artifact

- Use `assets/template.html`: slider is the source of truth for the whole
  page; clicking a section cycles only that section (focus + context).
- Charts: the template ships an inline-SVG helper (bar / line / scatter) —
  no external libraries, immune to CSP.
- Diagrams: `<pre class="mermaid">` blocks (see delivery notes below).
- Design rules: no boxes or borders around text; expandable sections are
  accent-colored with a `+`/`−` prefix; mobile-first, ≥17px font; sticky
  slider without a visual box.

### 5. Deliver — adapt to the environment

| Environment | Delivery |
|---|---|
| claude.ai / Claude Desktop | native artifact. Mermaid renders natively; keep everything inline — **no CDN scripts (strict CSP)** |
| Claude Code CLI | write the HTML file and open/send it; use a widget or artifact tool if available |
| Agent with a web-served directory | save the file there and return the link |
| Anything else | standalone HTML file (the template works offline) |

## Rules

- Never more than 5 levels, even if asked for "very detailed" — extra detail
  goes *inside* a level, not into a new one.
- The top level must be scannable in seconds; substantive prose lives only in
  deeper levels.
- PR review: the raw level links to the actual diff, never a partial copy.
- If the synthesis is worth keeping, offer to save it to the user's notes;
  the artifact itself is ephemeral.

## Roadmap (do not build unless asked)

- **Selection → action**: select a passage and ask "explain more / simplify /
  ELI5". Cheap v1: a floating toolbar that copies a ready-made prompt to the
  clipboard for pasting back into the chat.
