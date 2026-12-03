---
type: log
---
# Wiki Log

Append-only. Entry format: `## [YYYY-MM-DD] operation | Title`. Operations: `init`, `ingest`, `query`, `lint`, `schema`.

## [2026-12-02] init | Vault created
- Created `raw-sources/`, `wiki/`, `wiki/index.md`, `wiki/log.md`, and `CLAUDE.md` schema.

## [2026-12-03] schema | Tailor vault to life/money/career use
- Added `raw-sources/` subfolders: journal, goals, money, school, articles, courses, notes.
- Added `templates/` (journal-entry, weekly-review, money-snapshot).
- Added life-vault conventions to `CLAUDE.md` (hub page, weekly review op, safety guardrails).

## [2026-12-03] ingest | LLM Wiki (Karpathy)
- Saved pasted idea file to `raw-sources/articles/llm-wiki-karpathy.md`.
- Created [[2026-12-03-llm-wiki-karpathy]], [[llm-wiki]], [[how-to-use-this-vault]].

## [2026-12-03] ingest | Starting point (journal)
- Recorded owner's statement as `raw-sources/journal/2026-12-03-starting-point.md`.
- Created [[2026-12-03-starting-point]], [[me]], [[financial-freedom]], [[career-exploration]], [[quantitative-finance]], [[medicine]], [[business]], [[starter-roadmap]].

## [2026-12-03] schema | Make adding sources easier
- Added `.obsidian/` config: Daily Notes → `raw-sources/journal/` with journal template; Templates folder → `templates/`; new notes → `raw-sources/notes/`; attachments → `raw-sources/assets/`.
- Added `.gitignore` for Obsidian workspace/cache files.
- Allowed `YYYY-MM-DD.md` journal filenames in `CLAUDE.md`.

## [2026-12-03] schema | Remove duplicated idea file from CLAUDE.md
- The full LLM Wiki text was in both `CLAUDE.md` and `raw-sources/articles/llm-wiki-karpathy.md`. Trimmed `CLAUDE.md` to the schema plus a pointer to the raw source.
