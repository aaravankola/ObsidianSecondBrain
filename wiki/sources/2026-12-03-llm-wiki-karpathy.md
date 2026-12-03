---
type: source
tags: [meta, knowledge-management, llm]
created: 2026-12-03
updated: 2026-12-03
sources: [articles/llm-wiki-karpathy.md]
---
# Source: "LLM Wiki" — Andrej Karpathy

**Raw file:** `raw-sources/articles/llm-wiki-karpathy.md`
**Kind:** idea file / pattern description. It's the design document this vault is built on.

## Key points
- Typical LLM + documents setups (RAG, NotebookLM, file uploads) re-derive knowledge on every question, so **nothing accumulates**.
- The alternative: the LLM **incrementally builds and maintains a persistent wiki** of interlinked markdown that sits between you and your raw sources. Knowledge is "compiled once and then kept current."
- **Three layers:** raw sources (immutable) → wiki (LLM-owned) → schema (`CLAUDE.md`, co-evolved).
- **Three operations:** *ingest* (one source may touch 10–15 pages), *query* (good answers get filed back as pages), *lint* (health-check for contradictions, stale claims, orphans, gaps).
- Two navigation files: `index.md` (content catalog) and `log.md` (append-only timeline with grep-able headers).
- Explicitly lists **personal use** ("goals, health, psychology, self-improvement — filing journal entries, articles, podcast notes") as a fit.

## Notable claims
- At ~100 sources / hundreds of pages, an index file is enough and no embedding search is needed.
- People abandon wikis because "the maintenance burden grows faster than the value." An LLM's maintenance cost is near zero.
- Related in spirit to Vannevar Bush's Memex (1945). The unsolved part was "who does the maintenance."

## Quotes worth keeping
> "The wiki is a persistent, compounding artifact."

> "Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase."

> "The human's job is to curate sources, direct the analysis, ask good questions, and think about what it all means. The LLM's job is everything else."

## Connections
- [[llm-wiki]]: the concept this source defines
- [[how-to-use-this-vault]]: how the pattern is applied here
- [[me]]: the person this vault is for (personal use case)
