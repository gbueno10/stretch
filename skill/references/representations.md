# Choosing the representation per level

The abstraction ladder is not only text. Pick the form that matches the
content's nature and cardinality: the same listings deserve side-by-side cards
at 2 items, a table at dozens, a scatterplot at hundreds.

| Content | Representation | Notes |
|---|---|---|
| Argument, narrative, explanation | Condensed text | keywords → thesis sentence → prose |
| 2–3 comparable items | Side by side | columns, not a table |
| Dozens of comparable items | HTML table | sortable order = the argument |
| Hundreds of points, trends | Inline SVG chart | use the template helper: `chart('bar'\|'line'\|'scatter', data)` |
| Flow, architecture, process, timeline | Mermaid | `flowchart`, `sequenceDiagram`, `timeline` |
| Changes (PR / diff) | Intent list → decisions → raw diff | deepest level links to the real diff |
| Hierarchy / composition | Nested list or mermaid `mindmap` | prefer list if <3 branches deep |

## Chart guidance

- Inline SVG only — no Chart.js/D3/CDN. claude.ai artifacts block external
  scripts (CSP), and inline SVG works everywhere including offline.
- One chart answers one question. Put the question above the chart as its
  title ("Which condition understood the code better?").
- Numbers that fit in a sentence don't need a chart. Three numbers = text or
  a 3-row table. A chart earns its place at ~8+ data points.

## Mermaid guidance

- In claude.ai artifacts: native — just emit the block.
- In standalone HTML: the template loads mermaid from CDN *if online* and
  falls back to showing the diagram source as styled text. Flows should be
  understandable from the fallback text too (meaningful node labels).
