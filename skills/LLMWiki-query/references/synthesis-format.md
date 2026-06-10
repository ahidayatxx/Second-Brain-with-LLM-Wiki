# Synthesis Page Format

Synthesis pages live in `wiki/synthesis/`. They are created when a query produces a
substantial, reusable insight — one that connects multiple sources, resolves a tension,
or answers a question the user will want to return to. They are not summaries of a
single source (that is a source page's job). They are arguments built from many pages.

---

## Frontmatter Schema

```yaml
---
type: synthesis
title: "[Synthesis Title — a claim, not a topic]"
created: YYYY-MM-DD
modified: YYYY-MM-DD
status: draft | mature
tags: [relevant, tags]
related: ["[[Source Page A]]", "[[Source Page B]]", "[[Concept Page]]", "[[Entity Page]]"]
---
```

**Naming guidance:**
- Title should be a **claim or question**, not a topic label
- Good: "Why the LLM Wiki Fails at Team Scale" or "RAG vs Wiki: When to Use Each"
- Weak: "RAG Comparison" or "Team Wiki Notes"
- File as: `wiki/synthesis/Why the LLM Wiki Fails at Team Scale.md`

**Status:**
- `draft` — argument is substantive but may have gaps or unexamined counter-evidence
- `mature` — argument has been reviewed against multiple sources; counter-evidence addressed

---

## Full Synthesis Page Template

```markdown
---
type: synthesis
title: "[Synthesis Title]"
created: YYYY-MM-DD
modified: YYYY-MM-DD
status: draft
tags: [relevant, tags]
related: ["[[Source Page A]]", "[[Concept Page B]]", "[[Entity Page C]]"]
---

# [Synthesis Title]

**Thesis statement in one sentence. A specific claim, not a topic description.**

## The Question

What question prompted this synthesis? What was the user trying to figure out?
State it precisely — this is what future readers will use to decide if this page
is relevant to their current question.

## The Argument

The core reasoning, structured clearly. Each claim cites its source with [[wiki links]].

Where the argument has multiple stages or branches, use headers or numbered steps.
Where a single linear case builds to a conclusion, prose paragraphs work better.

Cite every non-obvious claim: "Per [[Source Page A]], the cost scales linearly past
100 sources. [[Concept Page B]] explains why this matters architecturally."

## Evidence For

Sources and reasoning that support the thesis.

- [[Source Page A]] — what it contributes and why it matters to this argument
- [[Source Page B]] — what it contributes
- [[Concept Page C]] — the framing or mechanism that makes this evidence relevant

## Evidence Against / Complications

Sources or considerations that complicate or contradict the thesis. This section is
not optional — a synthesis that ignores counter-evidence is advocacy, not analysis.

If counter-evidence is weak, explain why. If it is strong, acknowledge the limits
of the thesis in "Current Conclusion."

- [[Source Page D]] — what it argues and why it complicates the thesis
- [[Concept Page E]] — the tension or exception

## Current Conclusion

Given the evidence above, what is the best current answer to the question?

Be honest about confidence level. "The evidence strongly supports X" is different
from "The evidence leans toward X but [[Source D]] creates real doubt."

## What Would Change This Conclusion

What evidence, source, or finding would require revising this synthesis?

Being explicit about this makes the synthesis self-updating: when a new source is
ingested that matches these conditions, the agent knows to revisit this page.

Examples:
- "A controlled study comparing token costs at 50, 100, and 500 sources would either
  confirm or refute the linear scaling claim from [[Source B]]."
- "Evidence that qmd's re-ranking meaningfully closes the quality gap with index.md
  navigation would change the scale threshold recommendation."

## Sources Drawn On

Complete list of wiki pages that contributed to this synthesis:

- [[Source Page A]]
- [[Source Page B]]
- [[Concept Page C]] — as framing
- [[Entity Page D]] — for context on the tool discussed
```

---

## index.md Update (when filing a synthesis)

Add a row to the Syntheses table and increment the count in the header:

```markdown
## Syntheses

| Page | Thesis | Date |
|------|--------|------|
| [[Synthesis Title]] | One-line thesis statement | YYYY-MM-DD |
```

Header update:
```
> Last updated: YYYY-MM-DD | Sources: N | Concepts: N | Entities: N | Syntheses: N+1
```

---

## log.md Entry (when filing a synthesis)

```markdown
## [YYYY-MM-DD] query | [Question or Synthesis Title]

**Operation:** query
**Summary:** [What was asked; what synthesis was produced.]
**Pages created:** `wiki/synthesis/[Title].md`
**Pages updated:** `index.md` (Syntheses: N → N+1)
**Notes:** [Key tensions surfaced, gaps identified, what prompted the filing decision.]
```
