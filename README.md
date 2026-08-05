# stretch 🪗

**Abstraction levels for anything.** An [Agent Skill](https://agentskills.io)
that turns any dense content — a paper, an article, a PR, a codebase, your
notes — into an interactive artifact you can read at the altitude you choose:
a global slider moves the whole page between *essence → argument → detail*,
and tapping any section expands just that one.

Named after Ted Nelson's [StretchText](https://en.wikipedia.org/wiki/StretchText)
(1967), in the lineage of Bret Victor's
[*Up and Down the Ladder of Abstraction*](http://worrydream.com/LadderOfAbstraction/).

## Why

Agents generate far more output than humans can read. Verification and
comprehension don't have to happen at the densest layer — most of the time you
need the ideas, the decisions, the evidence, and *the option* to drill down to
the raw source. Stretch generates the levels as **projections of the source**:
every claim anchors back to the section, line, or diff it came from.

## Install

Claude Code:

```bash
npx degit gbueno10/stretch/skill ~/.claude/skills/stretch
```

Or add as a plugin: `/plugin marketplace add gbueno10/stretch`.

## Use

```
/stretch https://example.com/a-very-long-article
stretch this PR
stretch my notes on X — I don't have time to reread everything
```

The skill decides the number of levels (3 by default, 5 max), the
representation per level (text, table, chart, mermaid diagram — a hundred
comparable items become a scatterplot, not prose), and delivers the artifact
where your environment renders it best (claude.ai artifact, HTML file, or a
served link).

## Principles

- **Levels are projections, not summaries of summaries** — each level is
  generated from the source, and the deepest level *is* the source.
- **Dramatic difference** — the top level is keywords or a visual, never
  sentences. If two levels read alike, the artifact failed.
- **Anchored** — every section links to where it came from. Built for
  verification, not just skimming.
- **Boring tech** — one standalone HTML file, inline SVG charts, no build
  step, no CDN dependency required.
