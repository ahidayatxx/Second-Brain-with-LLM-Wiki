# LLM Wiki — Page Format Templates

All templates include the full frontmatter schema. Every wiki page (except `index.md` and
`log.md`) must begin with YAML frontmatter.

---

## Frontmatter Schema

```yaml
---
type: source | concept | entity | synthesis | meta
title: "Human-readable title"
created: YYYY-MM-DD
modified: YYYY-MM-DD
status: stub | draft | mature
tags: [tag1, tag2, tag3]
related: ["[[Page Name]]", "[[Another Page]]"]  # MUST be quoted — see note below

# Source pages only — add these fields:
source_file: raw/category/filename.md
source_type: article | paper | book | video | note | transcript
source_author: Author Name
source_year: YYYY
source_url: https://...

# Entity pages only — add this field:
entity_type: person | tool | project | organization | dataset
---
```

**YAML quoting rule for `related`:**
Wiki-links in the `related` field MUST be wrapped in double quotes:
```yaml
# CORRECT
related: ["[[Page Name]]", "[[Another Page]]"]

# WRONG — breaks YAML parsing
related: [[Page Name]], [[Another Page]]
```
In YAML, bare `[[` is interpreted as the start of a nested flow sequence (invalid
syntax). The quotes tell the parser to treat each value as a plain string. Bare
wiki-links cause frontmatter to fail silently or render as errors in Obsidian and
Astro wiki sites.

**Status levels:**
- `stub` — placeholder, minimal content, created by reference to acknowledge the concept exists
- `draft` — substantive content present, may have gaps or unresolved questions
- `mature` — comprehensive, well-linked, reviewed against multiple sources

**File naming:**
- Use `Title Case.md` everywhere
- No special characters except hyphens and spaces
- Source pages match the raw source filename: `raw/articles/Foo Bar.md` → `wiki/sources/Foo Bar.md`
- Concept and entity pages use the canonical name of the concept/entity

---

## Source Page Template — `wiki/sources/`

```markdown
---
type: source
title: "[Source Title]"
created: YYYY-MM-DD
modified: YYYY-MM-DD
status: draft
tags: [relevant, tags]
related: ["[[Concept Page]]", "[[Entity Page]]"]
source_file: raw/category/filename.md
source_type: article | paper | book | video | note | transcript
source_author: Author Name
source_year: YYYY
source_url: https://...
---

# [Source Title]

**One-sentence synthesis of the source's central argument or contribution.**

## Core Argument

2–4 sentences. What is this source actually claiming or showing? Distinguish the claim
from the evidence used to support it. Be precise — vague summaries compound into vague
wikis.

## Key Insights

- Insight stated in your own words — not quoted, reformulated for clarity and reuse
- Another insight with enough specificity to be useful months from now
- Note anything surprising, counterintuitive, or underemphasized by the source itself
- (Add as many as warranted; remove this placeholder)

## Evidence & Examples

Concrete cases, data points, or examples the source uses to support its argument.
Specific enough that you could reproduce the reasoning without re-reading the source.

## Limitations & Caveats

What does this source not cover? What assumptions does it rely on? Where might it be
wrong, outdated, or domain-specific in ways that limit generalization?

## Connections

- Supports: [[Concept or Claim]]
- Contradicts: [[Concept or Claim]] — brief note on the tension
- Extends: [[Source Page]] — how this builds on prior work
- See also: [[Entity Page]]

## Notable Quotes

> "Direct quote." — brief context or speaker attribution

> "Another quote if warranted."

## Raw Notes

[Notes from the discussion during ingestion — decisions on emphasis, domain context
provided by the user, anything that shaped how this source was processed.]
```

---

## Concept Page Template — `wiki/concepts/`

```markdown
---
type: concept
title: "[Concept Name]"
created: YYYY-MM-DD
modified: YYYY-MM-DD
status: stub | draft | mature
tags: [relevant, tags]
related: ["[[Related Concept]]", "[[Source Page]]"]
---

# [Concept Name]

**One-sentence definition. Crisp enough to distinguish this concept from adjacent ones.**

## What It Is

Clear, precise explanation. Distinguish from closely related concepts that a reader
might confuse this with. Write for someone who encounters this term in a source page
and clicks through wanting to understand it.

## Why It Matters

The practical or theoretical significance. Why does this wiki track this concept?
What decisions or analyses does understanding it enable?

## Key Claims & Evidence

What do sources in this wiki say about this concept? This section should grow with
every new source that touches this concept.

- Claim or finding from [[Source Page A]] — brief context
- Competing or complementary claim from [[Source Page B]]
- (Cite with [[wiki links]] — not prose references)

## Tensions & Debates

Where do sources disagree? What remains unresolved? What would resolve it?
This section is where contradictions are surfaced rather than buried.

## Related Concepts

- [[Concept A]] — one-line description of the relationship
- [[Concept B]] — one-line description of the relationship

## Examples

Concrete instantiations of this concept from sources or from the world.

## Open Questions

What don't we know yet about this concept? What would be worth investigating next?
What source or evidence is conspicuously absent?
```

---

## Entity Page Template — `wiki/entities/`

```markdown
---
type: entity
title: "[Entity Name]"
created: YYYY-MM-DD
modified: YYYY-MM-DD
status: stub | draft | mature
tags: [relevant, tags]
related: ["[[Related Entity]]", "[[Relevant Concept]]"]
entity_type: person | tool | project | organization | dataset
---

# [Entity Name]

**One-sentence description — who/what this is and why this wiki tracks them.**

## Overview

Who/what/when/where. The essential facts. For a person: role, affiliation, period of
relevance. For a tool: what it does, who made it, how it fits into the domain. For a
project: goals, scope, status.

## Key Contributions / Features

What is this entity notable for **in the context of this wiki's specific domain**?
Not a generic biography or feature list — focused on what matters for the questions
this wiki is trying to answer.

- Contribution or feature 1
- Contribution or feature 2
- (Add as warranted)

## Appearances in Sources

Every source page in this wiki that mentions this entity, with brief context:

- [[Source Page A]] — how this entity appears or is discussed
- [[Source Page B]] — context

## Connections

- [[Related Entity]] — relationship
- [[Relevant Concept]] — how this entity relates to this concept
```

---

## Synthesis Page Template — `wiki/synthesis/`

Synthesis pages are created when a query or discussion produces a substantial insight
worth preserving. They are not summaries of one source — they are arguments built from
multiple sources.

```markdown
---
type: synthesis
title: "[Synthesis Title]"
created: YYYY-MM-DD
modified: YYYY-MM-DD
status: draft | mature
tags: [relevant, tags]
related: ["[[Source Page A]]", "[[Source Page B]]", "[[Concept Page]]"]
---

# [Synthesis Title]

**Thesis statement in one sentence. A claim, not a topic.**

## The Question

What question prompted this synthesis? What was the user trying to figure out?

## The Argument

Structured reasoning. Each claim cites its source with [[wiki links]].
Paragraphs or bullet points depending on what's clearest.

## Evidence For

Sources and reasoning that support the thesis. [[Source Page]] citations.

## Evidence Against / Complications

Sources or considerations that complicate or contradict the thesis. Do not omit these —
a synthesis that ignores counter-evidence is just advocacy.

## Current Conclusion

Given the evidence above, what is the best current answer to the question?

## What Would Change This Conclusion

What evidence, source, or finding would require revising this synthesis?

## Sources Drawn On

- [[Source Page A]]
- [[Source Page B]]
- [[Concept Page]] — as framing
```

---

## index.md Structure

```markdown
# Wiki Index

> Last updated: YYYY-MM-DD | Sources: N | Concepts: N | Entities: N | Syntheses: N

---

## Sources

| Page | Summary | Source Type | Date Added |
|------|---------|-------------|------------|
| [[Source Name]] | One-line summary of central argument | article | YYYY-MM-DD |

---

## Concepts

| Page | Summary | Status |
|------|---------|--------|
| [[Concept Name]] | One-line definition or summary | draft |

---

## Entities

| Page | Type | Summary |
|------|------|---------|
| [[Entity Name]] | person | One-line description |

---

## Syntheses

| Page | Thesis | Date |
|------|--------|------|
| [[Synthesis Title]] | One-line thesis statement | YYYY-MM-DD |

---

## Meta

| Page | Type | Date |
|------|------|------|
| [[Lint YYYY-MM-DD]] | lint | YYYY-MM-DD |
```

---

## log.md Entry Format

`log.md` is append-only. Each entry starts with a parseable header.

```markdown
## [YYYY-MM-DD] ingest | Source Title

**Operation:** ingest
**Summary:** One sentence of what was ingested and the main outcome.
**Pages created:**
- `wiki/sources/Source Name.md`
- `wiki/concepts/New Concept.md`
**Pages updated:**
- `wiki/concepts/Existing Concept.md` — added evidence from this source
- `wiki/entities/Some Entity.md` — updated appearances
- `index.md` — Sources: N-1 → N; added 2 concepts
- `log.md` — this entry
**Notes:** Notes from the ingestion discussion. Contradictions flagged. Decisions on
emphasis. Synthesis filed if applicable. Anything the next session should know.
```

**Unix tip for parsing log.md:**
```bash
grep "^## \[" log.md | tail -5    # last 5 operations
```
