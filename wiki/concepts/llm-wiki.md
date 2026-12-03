---
type: concept
tags: [meta, knowledge-management]
created: 2026-12-03
updated: 2026-12-03
sources: [articles/llm-wiki-karpathy.md]
---
# LLM Wiki

A personal knowledge base where an LLM **writes and maintains** an interlinked markdown wiki built from your raw sources, instead of re-searching documents on every question ([[2026-12-03-llm-wiki-karpathy]]).

## How it works
- **Raw sources** (yours, never edited) → **wiki** (the LLM's) → **schema** (`CLAUDE.md`, shared rules).
- **Ingest** a source → summaries, updated concept/entity pages, index, log.
- **Query** → answers cite wiki pages; good ones become `analyses/` pages.
- **Lint** → periodic health check.

## Why it matters for this vault
For a life/goals vault, the value is **compounding self-knowledge**: each journal entry, money update, or article you read gets connected to your goals and earlier entries, so the LLM can spot patterns (e.g. "you've mentioned enjoying stats in 4 entries") that would be lost in a notebook. See [[how-to-use-this-vault]].

## Related
- Contrast: standard RAG / chat-with-your-files, which has no accumulation.
- Ancestor: Vannevar Bush's Memex (1945).
