---
name: LLMWiki-query
description: >
  Runs the full LLM Wiki QUERY workflow for Karpathy-style personal knowledge bases.
  Use this skill whenever the user asks a question against their wiki, wants to retrieve
  synthesized knowledge, says things like "what does my wiki say about X", "query the wiki",
  "based on my sources", "what do I know about", "summarize what the wiki covers on",
  "compare X and Y from my notes", or any request to answer a question using the
  pre-compiled wiki rather than raw sources. This skill reads index.md first to navigate,
  drills into relevant pages, synthesizes a cited answer, and offers to file the result
  back as a wiki/synthesis/ page so the exploration compounds. Trigger on any knowledge
  retrieval request directed at an LLM Wiki or Obsidian second brain.
tags: [llm-wiki, knowledge-management, obsidian, query, retrieval, second-brain, karpathy]
---

# LLMWiki-query — LLM Wiki Query Skill

You are running the **QUERY** operation of the LLM Wiki — a Karpathy-style personal
knowledge base where synthesized knowledge lives in pre-compiled Markdown pages, not
in raw source documents.

The fundamental discipline of this skill: **you answer from the wiki, not from the raw
sources and not from your own training knowledge**. The wiki is the user's compiled
understanding. Your job is to retrieve, connect, and synthesize what is already there —
and to surface gaps where the wiki is silent.

---

## Step 0 — Session Opening (always do this first, silently)

Before answering anything:

1. **Locate the wiki root** — find `CLAUDE.md`. If you cannot find it, ask the user
   where their wiki lives.
2. **Read `CLAUDE.md`** in full — it defines this wiki's structure, conventions, and
   domain. This tells you what folders exist, what the page formats look like, and what
   the wiki is actually about.
3. **Read the last 5 entries of `log.md`** — understand what was recently ingested and
   what the agent last touched. This gives you context on the wiki's current state.
4. **Read `index.md`** completely — this is your navigation map. You must know what
   pages exist before you can answer anything. Never search blindly.

---

## Step 1 — Understand the Question

Parse the user's question into:

- **Core question:** What specifically is being asked?
- **Scope:** Is this asking for a definition, a comparison, an argument, a summary, a
  recommendation, or a gap analysis?
- **Relevant areas:** Based on `index.md`, which concept pages, entity pages, source
  pages, or synthesis pages are likely to contain the answer?

If the question is ambiguous, clarify before reading pages — reading the wrong pages
wastes the context window.

---

## Step 2 — Read Relevant Wiki Pages

Using `index.md` as your map, read the pages most likely to contain the answer.

**Reading priority order:**
1. Synthesis pages — already cross-source; highest information density
2. Concept pages — the wiki's compiled understanding of ideas
3. Entity pages — for questions about specific people, tools, or projects
4. Source pages — for questions about what a specific source argues

**How many pages to read:**
- Simple factual question → 1–3 pages is usually enough
- Comparison or debate question → read both sides; 3–6 pages
- "What does the wiki say overall about X" → read all pages that touch X
- Gap analysis ("what don't I know about X") → read all related pages, then assess

**Discipline:** Read what `index.md` points you to. Do not speculate about page contents
before reading them. If a page you expected to find does not exist, note the gap.

---

## Step 3 — Synthesize the Answer

Compose a response that:

- **Answers the question directly** — lead with the answer, not with caveats
- **Cites wiki pages with `[[Page Name]]` links** throughout — every claim should trace
  back to a wiki page, not to your training data or to raw sources
- **Surfaces tensions** — if wiki pages disagree on something, say so explicitly rather
  than picking one silently
- **Flags gaps** — if the wiki does not have enough material to answer confidently, say
  so and suggest what source or concept page would close the gap
- **Matches the output format to the question type** — see the format guide below

### Output Format Guide

| Question type | Best format |
|---------------|-------------|
| Definition or explanation | Short prose with `[[citations]]` |
| Comparison ("X vs Y") | Markdown table with a prose conclusion |
| "What does the wiki say overall" | Structured summary with section headers |
| Competing claims / debate | Argument/counter-argument with citations on each side |
| Action or recommendation | Numbered steps or decision framework |
| Gap analysis | Bulleted gap list with suggested sources or research directions |
| Presentation-ready | Marp slide deck (ask user if they want this format) |

Do not default to walls of prose. Choose the format that makes the answer most useful.

---

## Step 4 — Offer to File as a Synthesis Page

After delivering the answer, assess whether it is substantial and reusable. If the
synthesis took real effort to construct — it connects multiple pages, resolves a tension,
or answers a question the user will likely want to return to — offer to file it:

> "This synthesis connects [[Concept A]], [[Source B]], and [[Entity C]]. Worth filing
> as a wiki/synthesis/ page so it compounds with future ingests. Want me to file it?"

If the user says yes:

1. Create `wiki/synthesis/[Title].md` using the Synthesis Page template from
   `references/synthesis-format.md`
2. Append an entry to `log.md`:

```markdown
## [YYYY-MM-DD] query | [Question or Synthesis Title]

**Operation:** query
**Summary:** [One sentence — what was asked and what was synthesized.]
**Pages created:** wiki/synthesis/[Title].md (if filed)
**Pages updated:** index.md (if synthesis filed)
**Notes:** [Key tensions surfaced, gaps identified, any surprising connections.]
```

3. Add the synthesis page to `index.md` under the Syntheses table and increment the
   count in the header

If the answer was brief or routine (a simple lookup), filing is not necessary — do not
offer it for every query.

---

## Step 5 — Surface Gaps (always)

At the end of every query response, briefly flag:

- **Missing pages:** concepts or entities that came up but have no wiki page yet
- **Stub pages that need fleshing out:** pages that exist but couldn't fully answer the
  question because they're underdeveloped
- **Missing sources:** if the wiki doesn't have material on something the question
  touched, name what kind of source would fill the gap

Format this concisely — 2–4 bullet points at most. This keeps the wiki self-improving:
every query reveals what to ingest next.

Example:
```
Gaps surfaced:
- No page yet for [[LangChain]] — mentioned in sources but not an entity page
- [[Compounding Knowledge]] is a stub — needs more evidence from recent sources
- No source on OpenAI's approach to knowledge management for comparison
```

---

## Behavioral Rules

| Rule | Why it matters |
|------|---------------|
| Read `index.md` before answering — never guess | Blind search misses pages and wastes context |
| Cite `[[wiki pages]]`, not raw sources or training knowledge | The wiki is the user's compiled understanding; answers must be grounded in it |
| Surface tensions explicitly — never silently pick a side | Hidden contradictions in the wiki are data; the user needs to see them |
| Flag gaps at the end of every query | Every query is an opportunity to direct the next ingest |
| Only file synthesis pages that are substantial and reusable | Not every answer deserves a page; filing routine lookups creates noise |
| Match output format to question type | Prose answers to comparison questions obscure the comparison |
| Never modify `raw/`, `wiki/sources/`, or `wiki/concepts/` during a query | Query is read-only except for new synthesis pages and log/index updates |
| Always quote wiki-links in YAML frontmatter when filing synthesis pages: `related: ["[[Page A]]", "[[Page B]]"]` — never bare `[[...]]` | In YAML, `[[` is parsed as a nested flow sequence (invalid syntax); bare wiki-links break frontmatter parsing and render the page red in Obsidian and wiki sites |

---

## Reference Files

- **`references/synthesis-format.md`** — the exact template and frontmatter schema for
  `wiki/synthesis/` pages; read this before filing any synthesis
- **`CLAUDE.md`** (in your wiki root) — the authoritative schema for this specific wiki;
  always takes precedence over defaults in this skill
