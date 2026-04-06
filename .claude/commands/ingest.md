# Ingest Source

Process a new source document from `raw/` into the wiki. If `$ARGUMENTS` is provided, use it as the filename. Otherwise, check `raw/` for any files not yet represented in `wiki/index.md`.

## Steps

1. **Read the source** fully. If it's very long, read in chunks. If it contains image references, view the images separately for additional context.

2. **Discuss with the human** (briefly). Share 3-5 key takeaways and ask if there's anything specific to emphasize or any context to add before filing.

3. **Create a source page** in `wiki/` named after the source (e.g., `raw/article-name.md` → `wiki/source-article-name.md`). Include:
   - YAML frontmatter with `type: source`, date, source filename, tags
   - A 200-500 word summary of the key information
   - Key claims, facts, or arguments as bullet points
   - Notable quotes (if any)
   - Connections to existing wiki pages using `[[wiki-links]]`

4. **Update or create entity pages** for important people, organizations, products, or places mentioned. Each entity page should accumulate information across sources.

5. **Update or create concept pages** for important ideas, frameworks, or themes. Link them to the source page and other relevant pages.

6. **Update existing wiki pages** where this source adds new information, contradicts existing claims, or provides additional evidence. Flag contradictions explicitly.

7. **Update `wiki/index.md`** — add entries for all new pages, update summaries for modified pages.

8. **Append to `wiki/log.md`** with format: `## [YYYY-MM-DD] ingest | Source Title`
   - List all pages created or updated.

9. **Verify** — read `wiki/index.md` to confirm it's consistent and all new pages are listed.
