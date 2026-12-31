---
description: Audit the current diff for this repo's known failure modes
---

Review the current changes (`git diff`, `git status`) for this repo's specific pitfalls. Check
at minimum:

- Registration/wiring contracts where identifiers or names must match across files.
- Any configuration/schema values that are declared but never consumed by the implementation.
- Edits to generated or bundled files (must be made in the source instead).
- Global-scope leaks (shared namespaces, global styles, singletons).
- Missing or mismatched test coverage for the changed surface.
- <repo-specific check>.

Report findings as a prioritized list with `file:line` references. Do not modify files unless I ask.
