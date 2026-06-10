# Second Brain Prompt (Revised — Skills Edition)

Build me a self-improving knowledge base - a "second brain" that grows smarter every time I use it. It is based on Andrej Karpathy's LLM Wiki pattern (pasted in full at the bottom of this prompt - read it first; it is the philosophy this whole system follows). No databases, no plugins, no code. Just plain folders and markdown files.

> **Note for Claude Code users:** This system is powered by three built-in skills —
> `LLMWiki-ingest`, `LLMWiki-query`, and `LLMWiki-lint` — which handle all operations
> automatically. You do not need to implement any logic manually.

---

## THE 3 BUILDING BLOCKS OF YOUR SECOND BRAIN

1. **Raw Sources** — the `raw/` folder. *(Karpathy: "Raw sources" — immutable, source of truth.)* Organized by type: `articles/`, `papers/`, `books/`, `videos/`, `notes/`. Never edited.

2. **Wiki** — the `wiki/` folder. *(Karpathy: "The wiki" — the LLM writes it, you read it.)* Contains the compiled, interlinked knowledge the skills maintain:
   - `wiki/sources/` — one page per ingested source
   - `wiki/concepts/` — timeless ideas, frameworks, mechanisms
   - `wiki/entities/` — people, tools, projects, organizations
   - `wiki/synthesis/` — cross-source analyses, comparisons, answers worth keeping
   - `wiki/meta/` — lint reports and structural health checks

3. **Schema** — `CLAUDE.md` at the wiki root. *(Karpathy: "The schema" — makes the LLM a disciplined wiki maintainer, not a generic chatbot.)* Defines folder structure, page formats, behavioral rules, and domain context. The skills read this first on every session.

**Navigation files** (also at wiki root, alongside `CLAUDE.md`):
- `index.md` — table of contents; updated by every skill operation
- `log.md` — append-only dated history of all ingests, queries, and lint passes
- `processed.md` — registry of raw files already ingested (prevents re-ingestion)

---

## TELL ME THE PLAN FIRST, THEN BUILD ON ONE "GO"

Don't interview me with a list of questions. Instead, in plain English, tell me exactly what you're about to do and wait for a single confirmation before creating anything. Specifically, tell me:

- **WHERE** you'll build it — I will tell you the folder to use; state the full path back to me so I can confirm it.
- **WHAT** you'll create — the folders and files listed in the Architecture section below.
- **THE DEFAULTS** you're assuming — purpose: everything in my life; I feed it mostly by pasting links/URLs; I run lint manually every 10–15 ingests.

Keep it to a few plain lines, then ask me to confirm with a simple "go" (and tell me I can change any default in my reply). Only build AFTER I confirm. Once I confirm, build everything, then ask the refinement questions at the very end.

---

## THE ARCHITECTURE

```
[your-wiki-folder]/          ← wiki root
├── CLAUDE.md                ← schema / operating manual (skills read this first)
├── index.md                 ← table of contents (updated on every operation)
├── log.md                   ← append-only operation history
├── processed.md             ← registry of ingested raw files
├── raw/                     ← immutable source of truth; never edited
│   ├── articles/
│   ├── papers/
│   ├── books/
│   ├── videos/
│   └── notes/
└── wiki/                    ← everything the skills write and maintain
    ├── sources/             ← one page per ingested source
    ├── concepts/            ← timeless ideas and frameworks
    ├── entities/            ← people, tools, organizations, projects
    ├── synthesis/           ← cross-source analyses and filed query answers
    └── meta/                ← lint reports and structural audits
```

> **HARD RULE:** `raw/` is immutable — the skills read from it but never modify it. All generated content lives inside `wiki/`. `[[wikilinks]]` resolve by filename across all `wiki/` subdirectories.

---

## THE 3 OPERATIONS (powered by skills)

### 1. INGEST — skill: `LLMWiki-ingest`

**Trigger:** Say "add this", "ingest this", "process this source", or drop a file path.

The skill:
1. Reads `CLAUDE.md`, last 5 log entries, and `index.md` (session context)
2. Reads the source file in `raw/` completely
3. Discusses key insights with you (the error-catching checkpoint)
4. Creates `wiki/sources/[Source Name].md`
5. Creates or updates all relevant concept and entity pages (typically 5–15 pages)
6. Appends an entry to `log.md`
7. Updates `index.md` with all new/updated pages
8. Records the source in `processed.md`

A single ingest touches 5–20 wiki pages. This is what makes the wiki compound.

### 2. QUERY — skill: `LLMWiki-query`

**Trigger:** Ask "what do I know about X?", "what does my wiki say about Y?", "compare X and Y", or any question directed at your accumulated knowledge.

The skill:
1. Reads `index.md` as a navigation map
2. Drills into relevant concept, entity, source, and synthesis pages
3. Synthesizes a cited answer using `[[wiki links]]` — not raw sources, not training data
4. Surfaces gaps and suggests what to ingest next
5. Offers to file substantial answers as `wiki/synthesis/` pages (say "save that" to confirm)

Filing an answer back into the wiki is what makes it self-improving — your explorations compound just like ingested sources do.

### 3. LINT — skill: `LLMWiki-lint`

**Trigger:** Say "lint the wiki", "health check", "find gaps", or "what needs updating". Run every 10–15 ingests or whenever the wiki feels stale.

The skill runs 7 checks:
1. **Contradictions** — claims in different pages that conflict
2. **Orphan pages** — pages no other page links to
3. **Important stubs** — stub pages that need fleshing out
4. **Stale claims** — pages whose content may have been superseded
5. **Missing pages** — `[[wikilinks]]` that point to non-existent pages
6. **Index gaps** — pages on disk not listed in `index.md`, or ghost entries
7. **Log gaps** — operations that happened but weren't recorded

Output: a prioritized `wiki/meta/Lint YYYY-MM-DD.md` report with recommended actions, quick wins it can fix immediately, and a research agenda for the next ingest session.

### Automatic: INDEX + LOG + PROCESSED

`index.md`, `log.md`, and `processed.md` are updated automatically by every skill operation. You never need to touch them manually:
- `index.md` — updated on every ingest, query (if a synthesis is filed), and lint pass
- `log.md` — a new entry appended on every operation
- `processed.md` — the ingested source is recorded after every ingest, so the skill knows what's new and never re-ingests the same file

### Manual: SESSION CAPTURE

When you end a substantive chat, say **"save this session"** and the key takeaways will be saved as a note in `raw/notes/` and ingested into the wiki. Things you only said in chat get preserved in the brain.

---

## NOW BUILD *(only after I've confirmed the plan above)*

- Create all folders: `raw/articles/`, `raw/papers/`, `raw/books/`, `raw/videos/`, `raw/notes/`, `wiki/sources/`, `wiki/concepts/`, `wiki/entities/`, `wiki/synthesis/`, `wiki/meta/`
- Create all files at wiki root: `CLAUDE.md`, `index.md`, `log.md`, `processed.md`
- Write `CLAUDE.md` as a clear operating manual: the architecture, the 3 operations and their skill names, the `log.md` + `processed.md` formats, the self-improving rule, the YAML frontmatter schema, and the hard rule that `raw/` is immutable.
- Seed `index.md` with an empty but structured table of contents (Sources, Concepts, Entities, Syntheses, Meta sections).
- Initialize `processed.md` as an empty registry with a header comment.
- Do NOT write code or install anything. Folders and markdown only.

---

## TEACH ME HOW TO USE IT — JUST 3 THINGS

Explain in plain, simple English, like to a smart non-technical friend.

### 1. FEED IT

Paste a link, file, or text into chat and say **"add this"**. The `LLMWiki-ingest` skill takes over: it reads the source, talks through the key points with you, then writes and links all the relevant pages automatically. A single article might update 10 pages.

*Example:* "Here's an article about attention mechanisms in transformers — add this." The skill creates a source page, updates your concepts on transformers and attention, links the entity page for the paper's authors, and logs the whole thing.

**Save a chat:** At the end of a good conversation, say **"save this session"** and the takeaways get filed into `raw/notes/` and ingested.

*(Optional: Point the Obsidian Web Clipper at your `raw/articles/` folder for one-click web clipping directly into your wiki.)*

### 2. ASK IT

Ask **"what do I know about X?"** and the `LLMWiki-query` skill reads your compiled wiki pages and gives you a cited answer — not a guess from the internet, but a synthesis of everything you've actually read. If you like the answer, say **"save that"** and it becomes a new `wiki/synthesis/` page, making the brain smarter for next time.

*Example:* "What do I know about the tradeoffs between RAG and wiki-style knowledge bases?" The skill reads your concept pages, surfaces tensions between sources, and gives you a comparison with `[[wiki links]]` to every relevant page.

### 3. LINT IT

Say **"lint the wiki"** every 10–15 ingests. The `LLMWiki-lint` skill scans everything, finds contradictions, orphan pages, broken links, and stale claims, then gives you a prioritized report with a research agenda — what to read next to fill the gaps. It fixes the easy stuff automatically (missing index entries, broken-link stubs) and flags the judgment calls for you.

*Example:* After 12 ingests, you run "lint the wiki". The skill finds that your `[[Attention Mechanism]]` page contradicts your `[[Transformer Architecture]]` page on a key claim, and that you have 3 orphan pages that should be linked from your main concept hubs.

---

**Commands you'll use day to day:**

| What you say | What happens |
|---|---|
| `"add this"` | `LLMWiki-ingest` skill — ingests the source |
| `"save this session"` | Key chat takeaways saved to `raw/notes/` |
| `"what do I know about ___"` | `LLMWiki-query` skill — cited answer from your wiki |
| `"save that"` | Files the answer as a `wiki/synthesis/` page |
| `"lint the wiki"` | `LLMWiki-lint` skill — health check + research agenda |

---

## AFTER YOU'VE BUILT EVERYTHING — ASK ME THESE REFINEMENT QUESTIONS

*(Only after the system is built.)*

1. What is the main **TOPIC / focus** for this wiki? (I defaulted to "everything in my life" — confirm that, or narrow it, e.g. a business, a subject I'm learning, content research.)
2. Want me to **PULL IN KNOWLEDGE FROM THE INTERNET** on that topic as a second step — i.e. proactively research and seed starter wiki pages around the things you care about, so the brain isn't empty on day one? (yes / no — and if yes, which topics)

---

## ANDREJ KARPATHY'S LLM WIKI PATTERN *(pasted in full — the philosophy to follow)*

### LLM Wiki

*A pattern for building personal knowledge bases using LLMs.*

This is an idea file, it is designed to be copy pasted to your own LLM Agent (e.g. OpenAI Codex, Claude Code, OpenCode / Pi, or etc.). Its goal is to communicate the high level idea, but your agent will build out the specifics in collaboration with you.

### The core idea

Most people's experience with LLMs and documents looks like RAG: you upload a collection of files, the LLM retrieves relevant chunks at query time, and generates an answer. This works, but the LLM is rediscovering knowledge from scratch on every question. There's no accumulation. Ask a subtle question that requires synthesizing five documents, and the LLM has to find and piece together the relevant fragments every time. Nothing is built up. NotebookLM, ChatGPT file uploads, and most RAG systems work this way.

The idea here is different. Instead of just retrieving from raw documents at query time, the LLM incrementally builds and maintains a persistent wiki — a structured, interlinked collection of markdown files that sits between you and the raw sources. When you add a new source, the LLM doesn't just index it for later retrieval. It reads it, extracts the key information, and integrates it into the existing wiki — updating entity pages, revising topic summaries, noting where new data contradicts old claims, strengthening or challenging the evolving synthesis. The knowledge is compiled once and then kept current, not re-derived on every query.

This is the key difference: **the wiki is a persistent, compounding artifact.** The cross-references are already there. The contradictions have already been flagged. The synthesis already reflects everything you've read. The wiki keeps getting richer with every source you add and every question you ask.

You never (or rarely) write the wiki yourself — the LLM writes and maintains all of it. You're in charge of sourcing, exploration, and asking the right questions. The LLM does all the grunt work — the summarizing, cross-referencing, filing, and bookkeeping that makes a knowledge base actually useful over time. In practice, I have the LLM agent open on one side and Obsidian open on the other. The LLM makes edits based on our conversation, and I browse the results in real time — following links, checking the graph view, reading the updated pages. Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase.

This can apply to a lot of different contexts. A few examples:

- **Personal:** tracking your own goals, health, psychology, self-improvement — filing journal entries, articles, podcast notes, and building up a structured picture of yourself over time.
- **Research:** going deep on a topic over weeks or months — reading papers, articles, reports, and incrementally building a comprehensive wiki with an evolving thesis.
- **Reading a book:** filing each chapter as you go, building out pages for characters, themes, plot threads, and how they connect. By the end you have a rich companion wiki. Think of fan wikis like Tolkien Gateway — thousands of interlinked pages covering characters, places, events, languages, built by a community of volunteers over years. You could build something like that personally as you read, with the LLM doing all the cross-referencing and maintenance.
- **Business/team:** an internal wiki maintained by LLMs, fed by Slack threads, meeting transcripts, project documents, customer calls. Possibly with humans in the loop reviewing updates. The wiki stays current because the LLM does the maintenance that no one on the team wants to do.
- Competitive analysis, due diligence, trip planning, course notes, hobby deep-dives — anything where you're accumulating knowledge over time and want it organized rather than scattered.

### Architecture

There are three layers:

**Raw sources** — your curated collection of source documents. Articles, papers, images, data files. These are immutable — the LLM reads from them but never modifies them. This is your source of truth.

**The wiki** — a directory of LLM-generated markdown files. Summaries, entity pages, concept pages, comparisons, an overview, a synthesis. The LLM owns this layer entirely. It creates pages, updates them when new sources arrive, maintains cross-references, and keeps everything consistent. You read it; the LLM writes it.

**The schema** — a document (e.g. `CLAUDE.md` for Claude Code or `AGENTS.md` for Codex) that tells the LLM how the wiki is structured, what the conventions are, and what workflows to follow when ingesting sources, answering questions, or maintaining the wiki. This is the key configuration file — it's what makes the LLM a disciplined wiki maintainer rather than a generic chatbot. You and the LLM co-evolve this over time as you figure out what works for your domain.

### Operations

**Ingest.** You drop a new source into the raw collection and tell the LLM to process it. An example flow: the LLM reads the source, discusses key takeaways with you, writes a summary page in the wiki, updates the index, updates relevant entity and concept pages across the wiki, and appends an entry to the log. A single source might touch 10–15 wiki pages. Personally I prefer to ingest sources one at a time and stay involved — I read the summaries, check the updates, and guide the LLM on what to emphasize. But you could also batch-ingest many sources at once with less supervision. It's up to you to develop the workflow that fits your style and document it in the schema for future sessions.

**Query.** You ask questions against the wiki. The LLM searches for relevant pages, reads them, and synthesizes an answer with citations. Answers can take different forms depending on the question — a markdown page, a comparison table, a slide deck (Marp), a chart (matplotlib), a canvas. The important insight: good answers can be filed back into the wiki as new pages. A comparison you asked for, an analysis, a connection you discovered — these are valuable and shouldn't disappear into chat history. This way your explorations compound in the knowledge base just like ingested sources do.

**Lint.** Periodically, ask the LLM to health-check the wiki. Look for: contradictions between pages, stale claims that newer sources have superseded, orphan pages with no inbound links, important concepts mentioned but lacking their own page, missing cross-references, data gaps that could be filled with a web search. The LLM is good at suggesting new questions to investigate and new sources to look for. This keeps the wiki healthy as it grows.

### Indexing and logging

Two special files help the LLM (and you) navigate the wiki as it grows. They serve different purposes:

`index.md` is content-oriented. It's a catalog of everything in the wiki — each page listed with a link, a one-line summary, and optionally metadata like date or source count. Organized by category (entities, concepts, sources, etc.). The LLM updates it on every ingest. When answering a query, the LLM reads the index first to find relevant pages, then drills into them. This works surprisingly well at moderate scale (~100 sources, ~hundreds of pages) and avoids the need for embedding-based RAG infrastructure.

`log.md` is chronological. It's an append-only record of what happened and when — ingests, queries, lint passes. A useful tip: if each entry starts with a consistent prefix (e.g. `## [2026-04-02] ingest | Article Title`), the log becomes parseable with simple unix tools — `grep "^## \[" log.md | tail -5` gives you the last 5 entries. The log gives you a timeline of the wiki's evolution and helps the LLM understand what's been done recently.

### Optional: CLI tools

At some point you may want to build small tools that help the LLM operate on the wiki more efficiently. A search engine over the wiki pages is the most obvious one — at small scale the index file is enough, but as the wiki grows you want proper search. `qmd` is a good option: it's a local search engine for markdown files with hybrid BM25/vector search and LLM re-ranking, all on-device. It has both a CLI (so the LLM can shell out to it) and an MCP server (so the LLM can use it as a native tool). You could also build something simpler yourself — the LLM can help you vibe-code a naive search script as the need arises.

### Tips and tricks

- **Obsidian Web Clipper** is a browser extension that converts web articles to markdown. Very useful for quickly getting sources into your raw collection.
- **Download images locally.** In Obsidian Settings → Files and links, set "Attachment folder path" to a fixed directory (e.g. `raw/assets/`). Then in Settings → Hotkeys, search for "Download" to find "Download attachments for current file" and bind it to a hotkey (e.g. `Ctrl+Shift+D`). After clipping an article, hit the hotkey and all images get downloaded to local disk. This is optional but useful — it lets the LLM view and reference images directly instead of relying on URLs that may break. Note that LLMs can't natively read markdown with inline images in one pass — the workaround is to have the LLM read the text first, then view some or all of the referenced images separately to gain additional context. It's a bit clunky but works well enough.
- **Obsidian's graph view** is the best way to see the shape of your wiki — what's connected to what, which pages are hubs, which are orphans.
- **Marp** is a markdown-based slide deck format. Obsidian has a plugin for it. Useful for generating presentations directly from wiki content.
- **Dataview** is an Obsidian plugin that runs queries over page frontmatter. If your LLM adds YAML frontmatter to wiki pages (tags, dates, source counts), Dataview can generate dynamic tables and lists.
- The wiki is just a **git repo** of markdown files. You get version history, branching, and collaboration for free.

### Why this works

The tedious part of maintaining a knowledge base is not the reading or the thinking — it's the bookkeeping. Updating cross-references, keeping summaries current, noting when new data contradicts old claims, maintaining consistency across dozens of pages. Humans abandon wikis because the maintenance burden grows faster than the value. LLMs don't get bored, don't forget to update a cross-reference, and can touch 15 files in one pass. The wiki stays maintained because the cost of maintenance is near zero.

The human's job is to curate sources, direct the analysis, ask good questions, and think about what it all means. The LLM's job is everything else.

The idea is related in spirit to Vannevar Bush's Memex (1945) — a personal, curated knowledge store with associative trails between documents. Bush's vision was closer to this than to what the web became: private, actively curated, with the connections between documents as valuable as the documents themselves. The part he couldn't solve was who does the maintenance. The LLM handles that.

### Note

This document is intentionally abstract. It describes the idea, not a specific implementation. The exact directory structure, the schema conventions, the page formats, the tooling — all of that will depend on your domain, your preferences, and your LLM of choice. Everything mentioned above is optional and modular — pick what's useful, ignore what isn't. For example: your sources might be text-only, so you don't need image handling at all. Your wiki might be small enough that the index file is all you need, no search engine required. You might not care about slide decks and just want markdown pages. You might want a completely different set of output formats. The right way to use this is to share it with your LLM agent and work together to instantiate a version that fits your needs. The document's only job is to communicate the pattern. Your LLM can figure out the rest.
