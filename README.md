# Second Brain with LLM Wiki

A self-improving personal knowledge base for Claude Code, built on Andrej Karpathy's **LLM Wiki** pattern — an LLM-maintained, compounding wiki of interlinked Markdown pages, instead of a RAG system that re-derives answers from scratch on every query.

> 📖 **Read the original idea first:** [Karpathy's LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

---

## What's in this repo

| File / Folder | Purpose |
|---|---|
| [`Second_Brain_Prompt.md`](./Second_Brain_Prompt.md) | The onboarding prompt — paste this into Claude Code to bootstrap a new wiki |
| `skills/LLMWiki-ingest/` | Skill: ingest a new source into the wiki |
| `skills/LLMWiki-query/` | Skill: query the wiki with cited answers |
| `skills/LLMWiki-lint/` | Skill: health-check the wiki (contradictions, orphans, stale pages) |

---

## Setup

### 1. Install the three skills

Copy each skill folder into your Claude Code skills directory:

```bash
cp -R skills/LLMWiki-ingest  ~/.claude/skills/
cp -R skills/LLMWiki-query   ~/.claude/skills/
cp -R skills/LLMWiki-lint    ~/.claude/skills/
```

Restart Claude Code (or start a new session) so the skills are picked up.

### 2. Bootstrap your wiki

Open Claude Code in the folder where you want your wiki to live, then paste the **entire contents** of [`Second_Brain_Prompt.md`](./Second_Brain_Prompt.md) into the chat window.

Claude will propose a plan (folder location, structure, defaults) and wait for you to confirm with **"go"** before creating anything.

### 3. Use it day to day

| Say this | What happens |
|---|---|
| `"add this"` | `LLMWiki-ingest` — ingests a new source |
| `"what do I know about ___"` | `LLMWiki-query` — cited answer from your wiki |
| `"save that"` | Files the answer as a synthesis page |
| `"lint the wiki"` | `LLMWiki-lint` — health check + research agenda |

---

## Attribution

- **LLM Wiki pattern** — [Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- **`Second_Brain_Prompt.md`** — based on a prompt by Jay E | RoboNuggets ([YouTube video](https://www.youtube.com/watch?v=K2BpNt3UBOQ)), adapted and revised by [Ahmad Hidayat](https://github.com/ahidayatxx) for use with the `LLMWiki-ingest`, `LLMWiki-query`, and `LLMWiki-lint` Claude Code skills

---

## Optional: Obsidian

This system works with plain folders and Markdown files — no special tooling required. However, [Obsidian](https://obsidian.md) is a great optional companion: it gives you a graph view, backlinks, and a clean way to browse your wiki while Claude Code maintains it.
