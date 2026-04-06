# Project Guidelines

## Code Principles

- Prefer simple, readable code over clever code
- Functions should do one thing; aim for under 50 lines per function
- Name variables and functions descriptively -- avoid abbreviations
- Do not leave dead code or commented-out code in the codebase
- Every public function or module should have a brief docstring or comment explaining its purpose

## File Organization

- Group related functionality into modules/directories
- Keep files focused -- if a file exceeds 300 lines, consider splitting it
- Place tests adjacent to source files or in a parallel `tests/` directory

## Git Conventions

- Write commit messages in imperative mood ("Add feature" not "Added feature")
- Keep the first line of commit messages under 72 characters
- Use a blank line between the summary and body if a body is needed
- Each commit should represent a single logical change
- Do not commit secrets, credentials, or `.env` files

## Pull Request Standards

- PR title should be concise and describe the change (under 70 characters)
- PR body must include a `## Summary` section with 1-3 bullet points
- PR body must include a `## Test plan` section explaining how to verify
- Keep PRs focused -- one feature or fix per PR

## Code Review Checks

Before submitting code, verify:
- No TODO comments left unresolved unless intentionally deferred
- No duplicated logic that could be extracted into a shared function
- Error handling is present for I/O operations and external calls
- No hardcoded magic numbers or strings -- use named constants

## When Adding Dependencies

- Prefer well-maintained packages with active communities
- Pin dependency versions explicitly
- Document why a dependency was added in the commit message

## Project-Specific Rules

<!-- Add language/framework-specific rules below as the project takes shape -->
<!-- Examples: -->
<!-- - Always use `bun`, not `npm` -->
<!-- - Run `bun run lint && bun run test` before creating a PR -->
<!-- - Never use `enum` -- prefer string literal unions -->
<!-- - Prefer `type` over `interface` -->
