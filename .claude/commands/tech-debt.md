# Tech Debt Report

Scan the entire repository and produce a tech debt report. Do NOT modify any files -- this is a read-only analysis.

## What to Scan For

1. **TODO/FIXME/HACK/XXX comments** -- list each with file, line number, and the comment text
2. **Long functions** -- any function or method over 50 lines (list file, function name, line count)
3. **Large files** -- any file over 300 lines (list file and line count)
4. **Duplicated code** -- identify blocks of 10+ lines that appear in multiple places
5. **Missing error handling** -- catch blocks that are empty, or async calls without try/catch
6. **Magic numbers/strings** -- hardcoded values that should be named constants
7. **Deeply nested code** -- blocks with 4+ levels of indentation

## Output Format

Organize findings by severity:

### Critical (fix soon)
- Items that could cause bugs or data loss

### Warning (fix when nearby)
- Items that hurt readability or maintainability

### Info (nice to have)
- Minor style or organizational improvements

End with a summary count: "Found X critical, Y warning, Z info items across N files."
