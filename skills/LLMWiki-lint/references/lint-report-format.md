# Lint Report Format — wiki/meta/Lint YYYY-MM-DD.md

Lint reports live in `wiki/meta/`. Each report is a snapshot of the wiki's structural
health at a point in time. They are not updated — a new lint pass creates a new file.
This preserves the history of how the wiki's health evolved over time.

---

## Frontmatter

```yaml
---
type: meta
title: "Lint YYYY-MM-DD"
created: YYYY-MM-DD
modified: YYYY-MM-DD
status: mature
tags: [lint, health-check, meta]
related: []
---
```

---

## Full Lint Report Template

```markdown
---
type: meta
title: "Lint YYYY-MM-DD"
created: YYYY-MM-DD
modified: YYYY-MM-DD
status: mature
tags: [lint, health-check, meta]
related: []
---

# Wiki Health Check — YYYY-MM-DD

**Wiki state at time of lint:**
Sources: N | Concepts: N | Entities: N | Syntheses: N | Pages scanned: N

**Summary:** [1–2 sentences. Total findings count by severity. Overall wiki health
assessment — e.g., "Wiki is structurally sound with minor orphan accumulation and
one significant contradiction requiring attention."]

---

## 🔴 High Priority

Issues that affect the correctness or reachability of wiki knowledge. Address before
the next ingest session.

### Contradictions

| Pages in Conflict | Conflicting Claims | Recommended Action |
|---|---|---|
| [[Page A]] vs [[Page B]] | Page A says X; Page B says Y | Update [[Page A]] with newer evidence from [[Source C]]; add Tensions entry |
| *(none found)* | | |

### Index Gaps — Missing Entries

Pages that exist on disk but are absent from `index.md` (invisible to Query workflow):

| File | Type | Action |
|------|------|--------|
| `wiki/concepts/Foo.md` | concept | Add to index.md Concepts table |
| *(none found)* | | |

### Index Count Mismatches

| Field | index.md says | Actual count | Fix |
|-------|--------------|--------------|-----|
| Sources | N | M | Update header to M |
| Concepts | N | M | Update header to M |
| *(correct)* | | | |

---

## 🟡 Medium Priority

Issues that degrade query quality or create navigational dead ends. Address within
the next 2–3 ingest sessions.

### Orphan Pages

Pages with no inbound `[[links]]` from any other wiki page:

| Page | Status | Should be linked from |
|------|--------|----------------------|
| [[Orphan Page]] | draft | [[Concept A]], [[Entity B]] |
| *(none found)* | | |

### Important Stubs

Stubs that are frequently referenced but underdeveloped:

| Page | Referenced by (count) | What's needed to flesh it out |
|------|----------------------|-------------------------------|
| [[Stub Page]] | 5 pages | Ingest [suggested source type] |
| *(none found)* | | |

### Stale Claims

Concept pages that were not updated during recent ingests that likely touched their topic:

| Page | Last modified | Later sources that may supersede | Recommended action |
|------|--------------|----------------------------------|-------------------|
| [[Concept X]] | YYYY-MM-DD | [[Source Y]] (ingested later) | Re-read [[Source Y]]; update Key Claims section |
| *(none found)* | | | |

### Missing Pages (Broken Links)

`[[wiki links]]` inside pages that point to non-existent files:

| Missing Page | Referenced in | Priority | Action |
|-------------|--------------|----------|--------|
| [[Missing Concept]] | [[Page A]], [[Page B]] | High (2 refs) | Create stub |
| [[Peripheral Entity]] | [[Page C]] | Low (1 ref) | Create stub or remove link |
| *(none found)* | | | |

---

## 🟢 Low Priority

Cosmetic or bookkeeping issues. Address when convenient.

### Index Ghost References

Entries in `index.md` pointing to files that no longer exist:

| Index entry | Status | Action |
|------------|--------|--------|
| [[Deleted Page]] | file missing | Remove from index.md |
| *(none found)* | | |

### Log Gaps

Pages whose `created:` dates have no matching log entry:

| Pages affected | Approximate date | Action |
|----------------|-----------------|--------|
| `wiki/concepts/X.md`, `wiki/entities/Y.md` | YYYY-MM-DD | Reconstruct log entry if possible |
| *(none found)* | | |

---

## Quick Wins Available

Actions that can be executed immediately without new source material or human judgment:

- [ ] Add N missing entries to `index.md` (files exist, just not indexed)
- [ ] Fix index header counts (Sources: X→Y, Concepts: X→Y)
- [ ] Create stubs for N broken links with 2+ references
- [ ] Add `[[back-links]]` to N orphan pages from their logical parents
- [ ] Remove N ghost references from `index.md`

**To execute:** "Apply quick wins" or "fix the easy ones."

---

## Research Agenda

Sources or topics to ingest that would close the most important gaps identified above.
Prioritized by impact on wiki quality.

1. **[Source type / topic]** — Would resolve the contradiction between [[Page A]] and
   [[Page B]] and flesh out the [[Important Stub]] page.
   *Suggested search:* "[search terms]"

2. **[Source type / topic]** — Would update the stale claims in [[Concept X]] with
   current evidence.
   *Suggested search:* "[search terms]"

3. **[Source type / topic]** — Would give [[Orphan Page]] enough material to connect
   it to the main knowledge graph.
   *Suggested search:* "[search terms]"

---

## Health Score

A rough summary for tracking wiki health over time:

| Category | Findings | Severity |
|----------|----------|----------|
| Contradictions | N | 🔴 High |
| Orphan pages | N | 🟡 Medium |
| Important stubs | N | 🟡 Medium |
| Stale claims | N | 🟡 Medium |
| Broken links | N | 🟡 Medium |
| Index gaps | N | 🔴 High |
| Log gaps | N | 🟢 Low |
| **Total findings** | **N** | |

*Previous lint:* [[Lint YYYY-MM-DD]] — [brief comparison to prior health, e.g.,
"Orphan count reduced from 6 to 4 since last lint; new contradiction introduced
by recent ingest."]

---

## Pages Scanned

Full list of pages read during this lint pass (for audit purposes):

**Sources (N):** [[Source A]], [[Source B]], ...
**Concepts (N):** [[Concept A]], [[Concept B]], ...
**Entities (N):** [[Entity A]], [[Entity B]], ...
**Syntheses (N):** [[Synthesis A]], ...
```

---

## log.md Entry for a Lint Pass

```markdown
## [YYYY-MM-DD] lint | Wiki Health Check

**Operation:** lint
**Summary:** Scanned N pages. Found N contradictions (high), N orphans, N broken links,
N stale concept pages (medium), N log gaps (low). Quick wins applied: N fixes.
**Pages created:** `wiki/meta/Lint YYYY-MM-DD.md`
**Pages updated:**
- `index.md` — corrected counts; added N missing entries; removed N ghost references
- `wiki/concepts/[Name].md` — created stub for broken link (if applied)
- `log.md` — this entry
**Notes:** [Most urgent finding. Top research agenda item. Any surprising discovery
during the scan that the next session should know about.]
```

---

## index.md Update for a Lint Report

Add to the Meta table (create the section if it doesn't exist):

```markdown
## Meta

| Page | Type | Date |
|------|------|------|
| [[Lint YYYY-MM-DD]] | lint | YYYY-MM-DD |
```

If multiple lint reports exist, list them newest-first.
