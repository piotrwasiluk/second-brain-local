# Query the Wiki

Answer a question using the wiki as the primary knowledge source. The question is: $ARGUMENTS

## Steps

1. **Read `wiki/index.md`** to identify relevant pages based on the question.

2. **Read the relevant pages**. Follow `[[wiki-links]]` to find additional context if needed. Read as many pages as necessary to give a thorough answer.

3. **Synthesize an answer** that:
   - Directly addresses the question
   - Cites wiki pages using `[[Page Title]]` links
   - Notes confidence level (how well-supported the answer is by sources)
   - Flags any contradictions or gaps in the wiki's coverage

4. **Suggest filing** — if the answer is substantial, reusable, or reveals a new insight, offer to save it as a **question** page in the wiki (`wiki/question-*.md`) with:
   - The question as the title
   - The synthesized answer
   - Links to all pages consulted
   - Frontmatter with `type: question`

5. **Identify gaps** — if the wiki can't fully answer the question, note:
   - What information is missing
   - What kind of source might fill the gap
   - Whether a web search could help

6. If a question page was created, update `wiki/index.md` and append to `wiki/log.md`.
