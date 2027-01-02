---
description: Bootstrap a repo (inherited or brand-new) — onboarding docs, primer, AGENTS.md, opencode.json, and workflow commands
---

You are running the **Repo Bootstrap Playbook** on the repository in the current working
directory.

First, locate the playbook folder (the directory named `opencode-repo-bootstrap`; it contains
`BOOTSTRAP.md` and a `templates/` directory). It usually lives inside a clone or extracted
download of the `OpenCodeBootstrap` repository. Use your file-search tools to find it; do not
assume a fixed path. Check in order:

1. Inside the current project or its ancestors (any `opencode-repo-bootstrap` or
   `repo-bootstrap` folder).
2. Common locations under the user's home directory — `Downloads`, `repos`, `projects`, `src`,
   `code` — and the home directory itself (e.g. `~/opencode-repo-bootstrap`).
3. A broader search from the user's home directory for `**/opencode-repo-bootstrap/BOOTSTRAP.md`
   (or any `BOOTSTRAP.md` next to a `templates/` directory), skipping large hidden/cache
   directories.

If you find it, read `BOOTSTRAP.md` and every file in `templates/` and follow them exactly.
If you cannot find it after searching, tell the user the playbook folder is missing and ask for
the path to their `BOOTSTRAP.md` — mention that without it, only the condensed procedure below
(without the template files) is available. If the user prefers not to provide a path, continue
with the condensed procedure, noting that generated docs may differ from the templates.

Apply these operating principles throughout:

- Read-only until you have presented a plan and the user approves. Use plan mode.
- Ask before assuming anything (use the question tool) — project type (existing vs brand-new),
  scope, stacks, artifacts, doc location, gitignore, walkthrough depth.
- Never widen opencode permissions; only narrow them relative to defaults.
- Never commit, push, or open PRs unless explicitly asked.
- Every architectural claim must trace to a real `path/to/file:line`.
- Do not duplicate the project's README; reference it.
- Keep `AGENTS.md` lean (it loads every session); put depth in `docs/`.

Decide first: **existing codebase** (full analysis) or **brand-new / near-empty project** (light
scaffold). The phases below note the greenfield path.

Then execute these phases:

**Phase 0 — Confirm scope.** Ask: existing vs brand-new (if brand-new, the intended stack and what
the project will do); goal (learn vs contribute); which stacks the user is new to; which artifacts
to create (`ONBOARDING.md`, primer, `AGENTS.md`, `opencode.json`, commands, `.gitignore`); whether
docs live in the repo `docs/` or outside; whether personal files should be gitignored; walkthrough
depth; anything not to touch. Default if the user says "do what you did before": all artifacts,
docs in-repo, gitignored, line-by-line walkthrough of the smallest unit.

**Phase 1 — Recon (read-only).** List the root and hidden files; read recent `git log`; detect
build/test/lint tooling (`package.json` scripts, `*.gradle*`, `pom.xml`, `Cargo.toml`, `go.mod`,
`pyproject.toml`, `Makefile`, CI workflows); read the README fully; locate entry points and
registries; list the source tree by module. **Greenfield:** skip the code search; inventory what
exists and confirm the intended stack, package manager, build/test commands, and layout.

**Phase 2 — Architecture map.** Explain the modules/languages and how they compile/bundle/deploy.
Produce a "concern → path" table and a runtime topology (what runs where; where the seams are).
**Greenfield:** propose a starter layout and recommended build/test commands instead.

**Phase 3 — Trace one reference slice.** Pick the smallest complete unit, trace it across every
layer with exact `file:line` evidence, and identify the "must match" contracts that fail silently
when broken. **Greenfield:** skip (nothing to trace); note it will be added once code exists.

**Phase 4 — `ONBOARDING.md`.** Reading order; repo map; build pipeline; wiring contract;
line-by-line walkthrough of the reference unit; one end-to-end data-flow trace; one extension
trace; "where do I change X?" table; gotchas. Use `templates/ONBOARDING.md.template`.
**Greenfield:** a lighter starter that documents intended structure/commands, marked to regenerate
later.

**Phase 5 — Primer (only if the user is new to a stack).** Teach concepts through the repo's own
files, with a concept→file cross-reference table and safe exercises. Use
`templates/PRIMER.md.template`. **Greenfield:** usually deferred; if requested, generate from the
stack's official docs and mark it provisional.

**Phase 6 — `AGENTS.md`.** Concise: what it is; exact commands; architecture map; extension/must-
match contracts; gotchas; verification expectations; pointers. Use `templates/AGENTS.md.template`.

**Phase 7 — `opencode.json`.** `$schema`; `references` for local docs and authoritative upstream
repos; `permission.bash` fences that only narrow access (read-only VCS allow; history-changing
ask; destructive/publishing deny; project build/test allow). Explain each addition in plain
language. Validate it parses as JSON. Use `templates/opencode.json.template`.

**Phase 8 — Commands, skills, subagents.** Create repo-workflow commands in
`.opencode/commands/` (`build`, `test`, `review`, `new-<unit>`), using `templates/commands/*`.
Only where they clearly reduce repetition. **Greenfield:** commands may be placeholders until the
tooling exists.

**Phase 9 — Housekeeping and verification.** Gitignore personal files if requested; validate
config; run the project's build/tests where feasible and report results; **if `/bootstrap` is
missing on this machine, offer to install it** (copy `bootstrap.command.md` to
`~/.config/opencode/commands/bootstrap.md`, then restart opencode) — do not install it silently;
summarize what was created and where; tell the user to restart opencode (config is not
hot-reloaded).

Do not finish before presenting the checklist of deliverables and confirming the build/tests, if
run, actually passed.
