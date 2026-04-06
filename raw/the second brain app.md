https://x.com/karpathy/status/2039805659525644595
**Karpathy is using LLMs as librarians, not just chatbots.**

Instead of asking an AI a one-off question and getting a throwaway answer, he's built a system where the AI continuously reads, organizes, and maintains a personal wiki from all the raw material he feeds it (articles, papers, images, code repos). The key insight is a simple pipeline:

**Collect → Compile → Query → File back**

1. **Collect**: Dump raw sources into a folder (web articles, PDFs, datasets — anything).
2. **Compile**: The LLM reads everything and builds a structured markdown wiki — summaries, categories, concept articles, cross-links. You don't write any of it yourself.
3. **Query**: Once it's big enough, you ask complex questions across the whole collection. The LLM navigates the wiki it built and synthesizes answers.
4. **Loop back**: The answers themselves get filed into the wiki, so every question you ask makes the system smarter.

He also runs "health checks" where the LLM audits the wiki for gaps, inconsistencies, or new connections worth exploring.

**Why this matters:** Most of us consume tons of information that effectively dies the moment we close the tab. This approach turns passive consumption into a living, queryable knowledge system. The AI does the tedious work — organizing, linking, summarizing — that humans never get around to doing.

**The catch:** Right now it's duct tape. Obsidian, CLI tools, custom scripts, browser extensions. Karpathy himself says someone should turn this into a real product. The commentary author agrees — whoever packages this into a simple app that auto-syncs your bookmarks, podcasts, and saved articles into a single AI-organized library is sitting on something big.

The fundamental shift he's describing: LLMs moving from "answer my question right now" to "be the ongoing curator of everything I know."