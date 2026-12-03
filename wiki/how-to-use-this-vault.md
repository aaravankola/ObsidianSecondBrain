---
type: analysis
tags: [meta, guide]
created: 2026-12-03
updated: 2026-12-03
sources: [articles/llm-wiki-karpathy.md, journal/2026-12-03-starting-point.md]
---
# How to use this vault

Applies the [[llm-wiki]] pattern ([[2026-12-03-llm-wiki-karpathy]]) to **life, money, and career** for [[me]].

## What goes in `raw-sources/` (you write/collect, never edited by Claude)
| Folder | Put here | Examples |
|---|---|---|
| `journal/` | Your own thoughts, dated `YYYY-MM-DD-topic.md` | Daily/weekly reflections, how an experiment felt, wins, frustrations, weekly reviews |
| `goals/` | Goal statements & plans you write | "Save $1,000 by June", semester goals, New Year goals |
| `money/` | Monthly money snapshots, earnings logs | `2026-12-money.md`: earned, spent, saved, invested; business revenue |
| `school/` | Grades, schedules, course choices, teacher feedback | Report cards, AP plans, test scores |
| `articles/` | Web clips (Obsidian Web Clipper), articles you read | Career articles, investing guides, a quant firm's blog post |
| `courses/` | Notes from courses, books, videos, podcasts | CS50P notes, book chapter notes, YouTube lecture notes |
| `notes/` | Anything else | Conversation with a doctor you shadowed, mentor advice, ideas |

**Rule of thumb:** if it's *your* raw input or something *you read*, it goes in `raw-sources/`. Don't polish it. Rough notes are fine.

## Templates
- `templates/journal-entry.md`: quick daily/whenever entry
- `templates/weekly-review.md`: 10-minute Sunday review
- `templates/money-snapshot.md`: monthly money check-in

## What to ask Claude
- **"Ingest my new journal entries"**: Claude reads them and updates [[me]], goals, and field pages.
- **"Weekly review"**: Claude summarizes the week from your entries and checks progress against [[starter-roadmap]].
- **"Which field am I leaning toward?"**: answered from your accumulated entries ([[career-exploration]]).
- **"Lint the wiki"**: health check and suggestions on what to read or try next.

## Habit that makes this work
Write **something** in `journal/` a few times a week, even 3 sentences. The wiki compounds only if sources keep coming in.
