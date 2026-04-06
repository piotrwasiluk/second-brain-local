# Simplify Changed Code

Review all code changed in the current branch compared to the base branch and fix issues found.

## Steps

1. Determine the base branch (usually `main` or `master`). Run `git log --oneline --all` if unsure.

2. Get the diff: `git diff <base-branch>...HEAD`

3. For each changed file, analyze the full file (not just the diff) for:
   - **Functions over 40 lines** -- break them into smaller, well-named functions
   - **Duplicated logic** -- extract shared patterns into reusable helpers
   - **Deep nesting** (3+ levels) -- flatten with early returns or guard clauses
   - **Overly complex conditionals** -- simplify or extract into named boolean variables
   - **Dead code** -- remove unused variables, unreachable branches, commented-out code

4. Make the improvements directly in the files.

5. After all changes, run any available test/lint commands to verify nothing is broken.

6. Summarize what you changed and why in a brief list.
