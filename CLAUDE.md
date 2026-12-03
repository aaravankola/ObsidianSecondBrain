# CLAUDE.md — Schema for this vault

You are the maintainer of this personal knowledge base (an "LLM Wiki", per Andrej Karpathy's pattern). Read this file at the start of every session.

## Concrete conventions for this vault

**Layout**
- `raw-sources/` — immutable source material. Read only. NEVER modify, rename, or delete anything here.
- `wiki/` — you own this entirely. The human reads it; you write it. The human does not hand-edit it.
- `wiki/index.md` — catalog of every wiki page: `- [[page]] — one-line summary`, grouped by category (Sources, Concepts, Entities, Comparisons & Analyses, Meta). Update on every ingest.
- `wiki/log.md` — append-only chronological log. Entry header format: `## [YYYY-MM-DD] ingest | Title` (ops: init, ingest, query, lint, schema, review). Never rewrite old entries.

**Page conventions**
- Filenames: lowercase-kebab-case `.md` (e.g. `wiki/sources/2026-12-02-article-title.md`, `wiki/concepts/spaced-repetition.md`). Links use Obsidian format `[[page-name]]`.
- Subfolders in `wiki/`: `sources/` (one summary per raw source), `concepts/`, `entities/` (people, orgs, products), `analyses/` (filed query answers, comparisons).
- Every page starts with YAML frontmatter: `type` (source|concept|entity|analysis), `tags`, `created`, `updated`, and `sources` (list of raw-source filenames that support it) — so Dataview works.
- Every source summary: key points, notable claims, quotes worth keeping, and a "Connections" section linking to concept/entity pages. Link back to the raw file by name.
- Cite claims to sources (`[[source-page]]`). Distinguish what a source says from your own synthesis.
- When new info contradicts an existing page, do not silently overwrite: record the contradiction in a `## Contradictions` section on the affected page, naming both sources and dates.
- Create a concept/entity page once a topic appears in 2+ sources or is clearly central to one. Avoid orphan pages: every page must be linked from `index.md` and from at least one other page.

**Workflows**
- *Ingest* (one source at a time by default): read the source → briefly discuss key takeaways with the human → write the source summary → create/update relevant concept & entity pages (a source may touch 10–15 pages) → update `index.md` → append to `log.md` → list every file touched.
- *Query*: read `index.md` first, drill into relevant pages, answer with citations to wiki pages. Offer to file valuable answers back as `wiki/analyses/` pages (and log them).
- *Lint* (weekly or on request): find contradictions, stale claims superseded by newer sources, orphan pages, concepts mentioned repeatedly without a page, missing cross-references, and data gaps. Write `wiki/lint-report.md` with specific fixes, suggest new questions/sources, and log it.
- Keep this file current: when we settle on a better convention, propose an edit to this schema and log it as `schema`.

**Life-vault conventions (added 2026-12-03)**
- Purpose: the owner's life, money, and career. Owner is a high-school sophomore exploring quantitative finance, medicine, and business, aiming to earn money and build toward financial freedom.
- `raw-sources/` subfolders: `journal/`, `goals/`, `money/`, `school/`, `articles/`, `courses/`, `notes/`. Journal files are named `YYYY-MM-DD.md` (daily note) or `YYYY-MM-DD-topic.md`. Web clips land in `articles/`, images in `assets/`. Obsidian settings in `.obsidian/` pre-point Daily Notes, Templates, and new notes at these folders.
- `wiki/entities/me.md` is the hub profile. Update its snapshot and history on every ingest that changes the picture.
- `wiki/analyses/starter-roadmap.md` is the active plan. Check new entries against it and record drift under `## Contradictions`.
- `wiki/concepts/career-exploration.md` keeps a field comparison table. Update it whenever an entry reveals interest or disinterest in a field.
- Extra op *weekly review*: summarize the week's raw entries, update `me`, roadmap progress, and the field table, then log as `review`.
- Templates live in `templates/` (not part of the wiki).
- Guardrails: the owner is a minor. Favor safe, legal, low-risk advice (earned income, custodial accounts with a parent/guardian, index funds, paper trading). Never encourage real-money speculation or get-rich-quick schemes. Label general facts vs. my synthesis, and point to official sources for rules that change (tax limits, work permits).


**Background**
- The full pattern this vault follows is Andrej Karpathy's "LLM Wiki" idea file: `raw-sources/articles/llm-wiki-karpathy.md` (summary: [[2026-12-03-llm-wiki-karpathy]]). Read it when unsure about intent.
