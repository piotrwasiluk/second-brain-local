# Commit and Create PR

Follow these steps precisely:

1. Run `git status` and `git diff --cached` to understand what is staged. If nothing is staged, run `git add -A` after confirming with the user which files to include.

2. Run `git log --oneline -5` on the current branch and `git log --oneline -5 main` (or `master`) to understand commit history and message style.

3. Draft a commit message:
   - First line: imperative mood, under 72 characters, describes the "why"
   - Blank line, then body if needed with additional context
   - Ask the user to confirm or edit the message before committing

4. Create the commit.

5. Push the branch to origin with `git push -u origin HEAD`.

6. Create a pull request with:
   - A concise title (under 70 characters)
   - A body containing:
     - `## Summary` with 1-3 bullet points describing the change
     - `## Test plan` with steps to verify the change
   - Ask the user to confirm before creating

7. Output the PR URL when done.
