# Second Brain — LLM Wiki Schema

This is a personal knowledge base maintained by an LLM. The human curates sources, directs analysis, and asks questions. The LLM does all the writing, cross-referencing, and maintenance.

## Architecture

```
raw/            # Immutable source documents (articles, papers, notes, images)
raw/assets/     # Downloaded images and attachments
wiki/           # LLM-generated markdown pages (the wiki)
wiki/index.md   # Content catalog — every wiki page listed with summary
wiki/log.md     # Chronological activity log
```

**Three layers:**
1. **Raw sources** (`raw/`) — immutable. The LLM reads from them but never modifies them.
2. **The wiki** (`wiki/`) — LLM-owned. Summaries, entity pages, concept pages, comparisons, synthesis. The LLM creates, updates, and maintains everything here.
3. **The schema** (this file) — conventions and workflows. Co-evolved by human and LLM.

## Page Conventions

### Frontmatter
Every wiki page must have YAML frontmatter:

```yaml
---
title: Page Title
type: source | entity | concept | comparison | synthesis | question
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [filename1.md, filename2.md]  # which raw sources informed this page
tags: [tag1, tag2]
---
```

### Page Types

- **source** — summary of a single raw source. One per source file.
- **entity** — a person, place, organization, product, or other named thing.
- **concept** — an idea, theory, framework, pattern, or theme.
- **comparison** — structured comparison of two or more entities or concepts.
- **synthesis** — cross-cutting analysis that draws from multiple sources and pages.
- **question** — an answered question filed back into the wiki for future reference.

### Linking
- Use `[[Page Title]]` wiki-link syntax (Obsidian-compatible).
- Every page should link to related pages. When creating or updating a page, check what other pages should link to it and update them too.
- Prefer linking to existing pages over creating new ones when the topic is already covered.

### Contradictions and Confidence
- When sources disagree, note the contradiction explicitly: `> **Contradiction:** Source A claims X, but Source B claims Y.`
- When a claim has weak support, note it: `> **Low confidence:** Based on a single source.`
- When new information supersedes old, update the old page and note what changed.

## Operations

### Ingest (use `/ingest`)
When the human adds a new source to `raw/`:
1. Read the source document fully.
2. Discuss key takeaways with the human if they're present (skip if batch-ingesting).
3. Create a **source** page in `wiki/` summarizing the key information.
4. Update or create **entity** and **concept** pages for important topics mentioned.
5. Update existing wiki pages where the new source adds, contradicts, or refines information.
6. Update `wiki/index.md` with the new and modified pages.
7. Append an entry to `wiki/log.md`.

A single source typically touches 5-15 wiki pages. This is expected.

### Query (use `/query`)
When the human asks a question:
1. Read `wiki/index.md` to find relevant pages.
2. Read the relevant pages.
3. Synthesize an answer with `[[wiki-links]]` as citations.
4. If the answer is substantial and reusable, offer to file it as a **question** page in the wiki.
5. If answering reveals gaps, note them and suggest sources to investigate.

### Lint (use `/lint`)
Periodically health-check the wiki:
1. **Contradictions** — pages that disagree with each other.
2. **Stale claims** — information superseded by newer sources.
3. **Orphan pages** — pages with no inbound links.
4. **Missing pages** — concepts or entities mentioned frequently but lacking their own page.
5. **Missing cross-references** — pages that should link to each other but don't.
6. **Data gaps** — important questions the wiki can't yet answer. Suggest sources to find.

## Writing Style

- Write in clear, direct prose. No filler.
- Use bullet points for lists of facts. Use prose for analysis and synthesis.
- Keep source summaries to 200-500 words unless the source is very long or dense.
- Entity and concept pages can grow over time as more sources are ingested.
- Use headers (`##`) to organize long pages. Keep a flat structure — avoid nesting beyond `###`.

## Git Conventions

- Write commit messages in imperative mood ("Add feature" not "Added feature")
- Keep the first line under 72 characters
- Each commit should represent a single logical change
- Do not commit secrets, credentials, or `.env` files

## Code Conventions (for any tooling built)

- Prefer simple, readable code over clever code
- Functions should do one thing; aim for under 50 lines
- Name variables descriptively — no abbreviations
- No dead code or commented-out code
