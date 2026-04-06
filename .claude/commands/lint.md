# Lint the Wiki

Perform a health check on the wiki. Do NOT modify files unless the human approves the suggested fixes.

## Checks

1. **Contradictions** — scan pages for conflicting claims. Look for `> **Contradiction:**` markers and check if they've been resolved. Also search for cases where pages disagree without it being flagged.

2. **Stale content** — identify pages whose `updated` date is significantly older than newer sources that cover the same topics.

3. **Orphan pages** — find pages in `wiki/` that have no inbound `[[links]]` from any other page.

4. **Missing pages** — find `[[wiki-links]]` that point to pages that don't exist yet. These are candidates for new pages.

5. **Missing cross-references** — identify pages that cover related topics but don't link to each other.

6. **Index consistency** — verify that every `.md` file in `wiki/` (except `index.md` and `log.md`) has an entry in `wiki/index.md`, and that no index entries point to nonexistent files.

7. **Frontmatter completeness** — check that all pages have valid YAML frontmatter with required fields (`title`, `type`, `created`, `updated`, `sources`, `tags`).

8. **Data gaps** — based on the wiki's current topics, suggest questions that can't be answered yet and what kind of sources might help.

## Output Format

```
## Wiki Health Report — YYYY-MM-DD

### Issues Found
- [CONTRADICTION] Page A vs Page B: <description>
- [ORPHAN] wiki/page-name.md — no inbound links
- [MISSING PAGE] [[Page Title]] — referenced by 3 pages but doesn't exist
- [STALE] wiki/page-name.md — last updated YYYY-MM-DD, newer sources available
- [MISSING LINK] wiki/page-a.md should link to wiki/page-b.md
- [INDEX] wiki/page-name.md not listed in index

### Suggested Actions
1. Create [[Page Title]] — referenced by X pages
2. Update wiki/page-name.md with information from raw/newer-source.md
3. Add cross-reference between wiki/page-a.md and wiki/page-b.md

### Data Gaps
- <question the wiki can't answer> — look for <type of source>
```

Append the health report to `wiki/log.md` after presenting it.
