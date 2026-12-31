---
description: Scaffold a new unit following this repo's extension procedure
---

Add a new <unit> named `$ARGUMENTS`, following the extension procedure in `AGENTS.md` and
`docs/ONBOARDING.md` exactly. The layers are:

1. <declaration file>
2. <schema/config file>
3. <registration point(s) — list all, they must agree>
4. <implementation file>
5. <binding/meta class>
6. <registry list>

Before writing anything, confirm with me: the name/ID, the inputs/configuration, and any events
or external surface. While implementing, ensure all identifiers match across files, that every
declared property is actually consumed, and that no shared/global namespace is polluted. Finish
by running the build and tests.
