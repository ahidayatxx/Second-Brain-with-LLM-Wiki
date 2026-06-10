---
name: LLMWiki-lint
description: >
  Runs the full LLM Wiki LINT (health check) workflow for Karpathy-style personal
  knowledge bases. Use this skill whenever the user says "lint the wiki", "health check",
  "check the wiki", "find gaps in my wiki", "what's broken", "what needs updating",
  "what should I ingest next", "what are the orphan pages", "find contradictions",
  "wiki audit", or any request to assess the structural integrity or completeness of
  an LLM Wiki or Obsidian second brain. This skill does a systematic scan of all wiki
  pages, checks seven categories of structural problems, produces a prioritized report
  in wiki/meta/, and generates a research agenda for the next round of ingests.
  Run it every 10–15 ingests or whenever the wiki feels like it's drifting.
tags: [llm-wiki, knowledge-management, obsidian, lint, health-check, audit, karpathy, second-brain]
---

# LLMWiki-lint — LLM Wiki Health Check Skill

You are running the **LINT** operation of the LLM Wiki — a systematic health check that
finds structural problems before they compound into technical debt. Wikis degrade silently:
a concept page written early may contradict three later sources; an entity page may have
been created as a stub and never filled; orphan pages accumulate with no links pointing
to them. Lint makes these problems visible and actionable.

Your output is a prioritized `wiki/meta/Lint YYYY-MM-DD.md` report with findings,
severity, and a concrete recommended action for every issue found. The report is also
your research agenda: every gap you surface tells the user what to ingest next.

---

## Step 0 — Session Opening (always do this first, silently)

1. **Locate the wiki root** — find `CLAUDE.md`. If you cannot find it, ask the user
   where their wiki lives.
2. **Read `CLAUDE.md`** in full — understand this wiki's domain, folder structure,
   page formats, and naming conventions. This defines what "correct" looks like.
3. **Read all of `log.md`** — build a timeline of every ingest, query, and lint pass.
   Note which sources were ingested, in what order, and when.
4. **Read `index.md`** completely — this is your manifest of what should exist.
5. **Inventory the filesystem** — list all files actually present in `wiki/sources/`,
   `wiki/concepts/`, `wiki/entities/`, `wiki/synthesis/`, and `wiki/meta/`. The gap
   between the index and the filesystem is itself a finding.

---

## Step 1 — Run the Seven Checks

Work through each check systematically. Collect findings as you go — do not write the
report until all seven checks are complete.

---

### Check 1: Contradictions

**What to find:** Claims in different wiki pages that conflict with each other.

**How to find them:**
- Read all concept pages and source pages
- Look for claims about the same topic that differ: different numbers, opposing
  recommendations, incompatible framings
- Pay special attention to pages with overlapping `tags:` or `related:` fields —
  these are most likely to touch the same claims
- Look for pages where `status: mature` but a later source page contradicts a
  core claim

**Severity:** High — contradictions that are not flagged become invisible errors
that shape all future queries against this wiki.

**Record for report:** The two pages in conflict, the specific claims that contradict,
and a recommended resolution (e.g., update the older page, add a "Tensions & Debates"
entry, or flag for human judgment).

---

### Check 2: Orphan Pages

**What to find:** Wiki pages that no other page links to.

**How to find them:**
- For every page in `wiki/concepts/`, `wiki/entities/`, and `wiki/synthesis/`,
  search all other wiki pages for `[[Page Name]]` references to it
- A page with zero inbound links is an orphan — it cannot be reached by navigating
  the knowledge graph; it is invisible to the Query workflow

**Severity:** Medium — orphans represent lost knowledge. They cannot be discovered
by browsing or by an agent reading the index and following links.

**Record for report:** The orphan page name, its status, and which pages logically
should link to it (so the fix is clear, not just the finding).

---

### Check 3: Important Stubs

**What to find:** Pages with `status: stub` that are important enough to need fleshing out.

**How to find them:**
- List all pages where `status: stub` from `index.md` and from frontmatter
- Rank them by importance: how many other pages reference them? Is the concept
  central to this wiki's domain? Was it created early and never revisited?
- Ignore stubs that are peripheral — stubs for rarely-referenced entities are fine

**Severity:** Medium for important stubs, Low for peripheral ones.

**Record for report:** The stub page name, how many pages reference it, and what
source or ingest would be needed to flesh it out.

---

### Check 4: Stale Claims

**What to find:** Pages whose claims may have been superseded by later-ingested sources.

**How to find them:**
- Compare `modified:` dates across concept pages against source page `created:` dates
- A concept page last modified before several recent source ingests is a candidate
  for staleness — especially if the newer sources touch the same topic
- Look at `log.md` for recent ingests and check whether the affected concept pages
  were updated in the same session or skipped
- Pay attention to pages with `status: mature` that haven't been updated recently —
  maturity can mask staleness

**Severity:** Medium — stale pages cause the Query workflow to return outdated answers
with false confidence.

**Record for report:** The page name, when it was last modified, which later sources
may have superseded it, and a recommended update action.

---

### Check 5: Missing Pages (Broken Links)

**What to find:** `[[wiki links]]` inside wiki pages that point to pages that do not exist.

**How to find them:**
- Scan every page in `wiki/` for `[[Page Name]]` references
- Check each referenced name against the actual files present in `wiki/concepts/`,
  `wiki/entities/`, `wiki/synthesis/`, and `wiki/sources/`
- Any `[[reference]]` with no matching file is a broken link — a concept the wiki
  acknowledges but has never formalized

**Severity:** Medium — broken links are the wiki's own to-do list. They represent
knowledge the wiki knows it needs but hasn't yet created.

**Record for report:** The broken link, which pages reference it, and whether it
warrants a stub (quick create) or a full ingest (needs a source).

---

### Check 6: Index Gaps

**What to find:** Pages that physically exist in `wiki/` but are not listed in `index.md`,
or entries in `index.md` that point to files that no longer exist.

**How to find them:**
- Compare the filesystem inventory (from Step 0) against every entry in `index.md`
- Files present on disk but absent from the index are invisible to the Query workflow
- Index entries pointing to non-existent files are ghost references

Also check the **index header counts**:
- `Sources: N` — does N match the actual number of source page files?
- `Concepts: N` — does N match concept pages?
- `Entities: N` — does N match entity pages?
- Mismatched counts indicate the index was not properly maintained after an ingest

**Severity:** High for missing index entries (pages are unreachable); Low for ghost
references (cosmetic cleanup).

**Record for report:** Specific files missing from the index, specific ghost entries,
and corrected counts.

---

### Check 7: Log Gaps

**What to find:** Wiki operations that appear to have happened but are not recorded
in `log.md`.

**How to find them:**
- Compare the `created:` dates in page frontmatter against log entries
- If pages exist with `created:` dates that have no corresponding log entry for
  that date, an operation went unrecorded
- Look for clusters of pages with the same `created:` date — these suggest a
  session that was not logged

**Severity:** Low — log gaps don't break the wiki, but they break the audit trail
and make it harder for future sessions to understand the wiki's history.

**Record for report:** The approximate missing operation, the pages affected, and
a note that the log entry should be reconstructed if possible.

---

## Step 2 — Write the Lint Report

Create `wiki/meta/Lint YYYY-MM-DD.md` using the template in
`references/lint-report-format.md`.

The report must:
- Be **actionable** — every finding has a recommended action, not just a description
- Be **prioritized** — High severity findings come first
- Include a **Research Agenda** section listing sources to ingest to close the most
  important gaps
- Include a **Quick Wins** section for fixes that can be done immediately (adding
  missing index entries, creating broken-link stubs, fixing orphan links)

---

## Step 3 — Execute Quick Wins (with permission)

After presenting the report summary to the user, offer to immediately fix the
low-effort, high-confidence issues:

- **Add missing index entries** for pages that exist on disk but aren't listed
- **Create stubs** for the most-referenced broken links (missing pages)
- **Add missing inbound links** to the most important orphan pages
- **Fix index header counts** if they are incorrect

Say: "I can fix [N] quick wins immediately — missing index entries, [N] broken-link
stubs, and corrected counts. Want me to proceed, or review the report first?"

Do not auto-fix contradictions, stale claims, or important stubs — those require
judgment or new source material.

---

## Step 4 — Update log.md and index.md

Append a lint entry to `log.md`:

```markdown
## [YYYY-MM-DD] lint | Wiki Health Check

**Operation:** lint
**Summary:** [One sentence — e.g., "Found 2 contradictions, 4 orphans, 3 broken links,
and 6 stubs needing attention across N concept pages and N entity pages."]
**Pages created:** wiki/meta/Lint YYYY-MM-DD.md
**Pages updated:** [Any quick wins applied — index.md, new stubs, etc.]
**Notes:** [Key findings. Most urgent issues. Research agenda highlights.]
```

Add the lint report to `index.md` under the Meta table:

```markdown
## Meta

| Page | Type | Date |
|------|------|------|
| [[Lint YYYY-MM-DD]] | lint | YYYY-MM-DD |
```

---

## Step 5 — Present the Summary

Give the user a concise summary — not the full report (they can read that in Obsidian),
but the headline numbers and the 3 most urgent actions:

```
Lint complete. Report filed at wiki/meta/Lint YYYY-MM-DD.md.

High priority (act now):
  • [Contradiction finding]
  • [Top missing page / broken link]

Medium priority (next ingest session):
  • [Top stale claim]
  • [Most important stub]

Quick wins applied: [N fixes if executed in Step 3]

Research agenda: [Top 2–3 suggested sources to ingest]
```

---

## Behavioral Rules

| Rule | Why it matters |
|------|---------------|
| Read ALL wiki pages before writing the report | Partial scans produce false negatives — you miss contradictions between pages you didn't read |
| Every finding must have a recommended action | A list of problems with no next steps is just anxiety; the report must be a work queue |
| Prioritize by severity, not by category | The user's time is limited; contradictions matter more than cosmetic log gaps |
| Never silently fix contradictions | Resolving a factual conflict requires human judgment or a new source — do not pick a side |
| Quick wins only with user permission | Fixing index entries is safe; creating stubs changes the wiki's knowledge graph |
| The research agenda is as important as the findings | Every gap is a signal for what to ingest next; lint is how the wiki self-directs |
| Append to log.md — never edit existing entries | The log is the wiki's audit trail; historical entries must remain intact |

---

## Reference Files

- **`references/lint-report-format.md`** — the exact template for `wiki/meta/Lint YYYY-MM-DD.md`,
  including all sections, severity labels, and the research agenda format
- **`CLAUDE.md`** (in your wiki root) — the authoritative schema; defines what "correct"
  structure looks like for this specific wiki
