# Repo Bootstrap Playbook

A reusable procedure for an opencode session to **get oriented in a repo** — one you have just
inherited, **or a brand-new / near-empty project you are starting** — and **produce a durable,
reusable setup** around it: onboarding docs, a language primer, an `AGENTS.md`, an
`opencode.json`, and repo-specific commands.

It is designed to be dropped into a brand-new session in a repo the model has never seen. The
ignition-module work is the worked example that shaped it, but everything here is stack-agnostic:
it applies to any language, framework, or project type, and the phases adapt by discovering the
project's actual tooling rather than assuming a stack. Phase 0 branches between an **existing**
codebase (full analysis) and a **greenfield** project (light scaffold).

**How to use it**

- Paste this file's contents into a new session, or reference it (`@BOOTSTRAP.md`), then say
  "run the bootstrap playbook on this repo."
- Or install it as a global command (see `INSTALL.md`) and type `/bootstrap`.
- Run the session from the root of the project you want to bootstrap; the phases act on opencode's
  current working directory (do not run it from the folder this playbook lives in).
- It assumes opencode. The codebase-analysis phases work with any tool; the configuration
  phases (6-9) are opencode-specific.

---

## Operating principles (apply throughout)

1. **Read-only first.** In every project you start in plan mode (read, search, never edit) until
   you have presented a plan and the user approves.
2. **Ask before assuming.** Use the question tool for anything ambiguous rather than guessing.
   Never invent stack details, deployment model, or user intent.
3. **Never widen access on your own.** When adding permissions, only ever *narrow* them relative
   to opencode's defaults. Flag anything that grants the agent new capability and get explicit
   approval.
4. **Never commit, push, or open PRs unless explicitly asked.**
5. **Evidence over vibes.** Every architectural claim in the docs should trace to a real
   `path/to/file:line`. If you cannot find it, say so.
6. **Do not duplicate the project's own README.** Reference it. Onboarding docs explain *where
   things are and how they connect*; the README explains *what the product does*.
7. **Keep `AGENTS.md` lean.** It is injected into every session's context. Depth belongs in
   `docs/`, loaded on demand.

---

## Phase 0 — Confirm scope (ask, don't assume)

Before touching anything, ask the user:

- **Is this an existing codebase or a brand-new / near-empty project?** (This selects the branch
  used in Phases 1-5. If greenfield, also ask: what stack/tooling do you intend, and what will the
  project do?)
- What is your goal: understand the codebase, start contributing, or set up tooling?
- Which languages/frameworks are you new to? (determines whether to write a primer)
- Which artifacts should I create: `ONBOARDING.md`, a primer, `AGENTS.md`, `opencode.json`,
  custom commands, a `.gitignore` update?
- Should the docs live in the repo's `docs/` (shared/committed) or outside it (personal)?
- Should personal opencode files (`AGENTS.md`, `opencode.json`, `.opencode/`, personal docs) be
  added to `.gitignore`?
- How deep should the reference walkthrough go: line-by-line or section summaries?
- Anything I must NOT change or run?

Record the answers and proceed. If the user says "just do what you did before," default to:
create all artifacts, docs in the repo `docs/`, gitignore personal files, line-by-line
walkthrough of the smallest complete unit (component, endpoint, command, module, or script).

**Existing vs greenfield.** Phases 1-5 below describe the existing-codebase path. For a greenfield
project there is no code to recon or trace, so instead: confirm the intended stack and tooling
(Phase 1), propose a starter layout and build/test commands rather than mapping existing code
(Phase 2), skip Phase 3, and write lighter starter docs (Phases 4-5) explicitly marked to be
regenerated once the project has real code. Phases 6-9 are the same for both, except that for
greenfield the commands may be placeholders until the tooling exists.

---

## Phase 1 — Recon (read-only)

Goal: build a factual inventory. Do not edit anything.

1. **Top level and VCS history**
   - List the repo root (including hidden entries) and recent commits (`git log --oneline -15`).
   - Note the default branch, license, and any tooling at the root.
2. **Detect the build/test/lint system** (see Appendix C for the full per-ecosystem map):
   - Node: `package.json` (scripts), lockfiles, `tsconfig.json`, webpack/vite/rollup configs.
   - Java/Kotlin: `build.gradle(.kts)`, `settings.gradle(.kts)`, `pom.xml`, `gradle.properties`.
   - Rust: `Cargo.toml`; Go: `go.mod`, `Makefile`.
   - Python: `pyproject.toml`, `setup.py`, `requirements*.txt`, `tox.ini`, `pytest.ini`.
   - Other: `Makefile`, `CMakeLists.txt`, `Dockerfile`, `docker-compose.yml`,
     `.github/workflows/*`.
3. **Find the documentation** already present: `README*`, `CONTRIBUTING*`, `docs/`, wiki links.
   Read the README fully; it is usually the highest-signal file.
4. **Locate entry points and registries** — the places that "wire everything together":
   application entrypoints, module/plugin registries, route tables, dependency-injection setup,
   configuration loaders.
5. **List the source tree** by directory (excluding vendored/build output) to understand module
   boundaries.

**If greenfield:** skip the code search. Inventory whatever exists (often just a README or
nothing), then confirm with the user the intended language/framework, package manager, build/test
commands, and layout conventions to encode.

Deliverable: a short internal inventory you will use in Phase 2. Summarize it to the user.

---

## Phase 2 — Architecture map

Explain the system in terms the user's mental model can hold:

- **Modules/languages and how they relate.** For each language or subproject, say what it owns
  and how it is compiled, bundled, or deployed. If the build produces a single artifact from
  several languages, diagram that pipeline (which step runs first, what it emits, where it goes).
- **Key-file location table.** A two-column table: concern → exact path. Cover entry points,
  registries, configuration, data models, API surface, tests.
- **Runtime topology.** What runs where (server/browser/CLI/worker), and where the seams are
  (HTTP, RPC, events, files).

**If greenfield:** there is no existing architecture; instead propose a starter module/layout plan
for the intended stack, with the build/test commands you recommend.

Deliverable: this becomes the "Architecture map" and "Repo map" sections of `ONBOARDING.md`.

---

## Phase 3 — Trace one reference slice

Pick the **smallest complete unit** that exercises the system end to end: the simplest entry
point, command, endpoint, module, or UI component. Then trace it across every layer, recording
exact `file:line` evidence:

- Where it is declared/registered.
- Where its schema/interface/config lives.
- Where its logic lives.
- How it connects to anything external.
- How it is tested.

Also identify the **"must match" contracts** — identifiers, names, or schemas that have to agree
across files for the system to work, and what fails silently when they do not. These are often
the single most valuable thing you can document.

**If greenfield:** there is nothing to trace yet — skip this phase and note that the walkthrough
will be added once the project has code.

Deliverable: the line-by-line walkthrough for `ONBOARDING.md`.

---

## Phase 4 — Produce `ONBOARDING.md`

Use `templates/ONBOARDING.md.template`. Required sections:

1. Start-here reading order (the 3-6 files that reveal the most).
2. Repo map (annotated directory tree).
3. Language/build model and the build pipeline.
4. The wiring contract for the reference unit (including the "must match" rules).
5. Line-by-line (or section-by-section) walkthrough of the reference unit.
6. One data-flow trace end to end.
7. One "extension procedure" trace (how to add a new instance of the unit).
8. "Where do I change X?" table mapping common tasks to files and whether a rebuild is needed.
9. Gotchas (global state, generated files, stale comments, ordering constraints).
10. Pointer to the primer and to `AGENTS.md`.

**If greenfield:** write a lighter starter version that documents the intended structure, layout,
and commands. Mark it clearly as a stub to be regenerated once the project has code.

---

## Phase 5 — Produce a language/framework primer (only if needed)

If the user is new to a stack used in the repo, write a primer using `templates/PRIMER.md.template`.
Rules:

- Teach concepts **through the repo's own files**, with `file:line` references and a
  "concept → file" cross-reference table.
- Cover: the core mental model, the syntax/idioms they will actually see, the framework's
  lifecycle/state model, and the framework-specific glue the repo relies on.
- End with small, safe exercises that do not require a full rebuild where avoidable.
- Do not reproduce the official docs; link them.
- The template offers a UI/framework heading list and an alternate list for non-UI stacks
  (libraries, CLIs, services). Pick the matching one and delete the other.
- **If greenfield:** the primer is usually deferred. If the user wants one now, generate it from
  the intended stack's official docs rather than from repo files, and mark it provisional.

---

## Phase 6 — Produce `AGENTS.md`

Use `templates/AGENTS.md.template`. This file is injected into **every** session, so it must be
concise and high-signal. Sections:

1. What the project is (2-4 sentences).
2. Commands (build, test, lint, typecheck, focused variants) — exact and copy-pasteable.
3. Architecture map (the concern → path table; point to `ONBOARDING.md` for depth).
4. Conversion/extension contracts (the "must match" rules and the steps to add a unit).
5. Gotchas (build artifacts, global state, ordering, stale docs).
6. Verification expectations (what must pass before work is "done").
7. Pointers (`README.md`, `docs/...`).

Keep it under roughly 200 lines. If it grows, move depth to `docs/` and reference it.

---

## Phase 7 — Produce `opencode.json`

Use `templates/opencode.json.template`. Include:

- `"$schema": "https://opencode.ai/config.json"`.
- **`references`** for on-demand context:
  - a local `docs` reference (if docs exist in or outside the repo);
  - one or more authoritative upstream repositories for the domain (the framework's SDK
    examples, spec repos, etc.), each with a `description`.
- **`permission.bash` fences** — *narrowing* only:
  - read-only VCS (`status`, `diff`, `log`) → `allow`;
  - history-changing (`commit`, `reset`, `checkout`, `merge`, `rebase`, `stash pop`) → `ask`;
  - destructive/publishing (`push`, `clean -fdx`, history rewrites) → `deny`;
  - the project's own build/test commands → `allow`.
  Remember last matching rule wins; put broad patterns first.

Do **not** add `"*": "allow"` or grant new capabilities without explicit user approval. Validate
the file parses as JSON before finishing.

Explain each reference and permission you add, in plain language, when you present the file.

---

## Phase 8 — Commands, skills, subagents

Create repo-workflow commands in `.opencode/commands/` (or `~/.config/opencode/commands/` for
global). Use `templates/commands/*` as starting points:

- `build` — run the canonical build and interpret failures.
- `test` — run the test suite and surface failures with tracebacks.
- `review` — audit a diff for this repo's specific failure modes (contracts, generated files,
  global-state leaks).
- `new-feature` / `new-<unit>` — scaffold the repo's extension procedure with `$ARGUMENTS`.

Commands support `$ARGUMENTS`, positional `$1`/`$2`, shell injection with `` !`cmd` ``, and
`@file` references. Consider a **skill** (`.opencode/skills/<name>/SKILL.md`) instead when the
guidance should load automatically based on the task; a **subagent**
(`.opencode/agents/<name>.md`, `edit: deny`) when you want an isolated, read-only reviewer.

Only create these when they clearly reduce repetition. Do not create a command for a one-off. For a
greenfield project, commands may be placeholders until the tooling exists.

---

## Phase 9 — Housekeeping and verification

1. **Gitignore personal files** (only if the user asked). Add a clearly-labelled section for
   `AGENTS.md`, `opencode.json`, `.opencode/`, and any personal docs.
2. **Validate config**: parse `opencode.json` as JSON; confirm no unknown keys.
3. **Run the project's own checks** if feasible and the user permits: build, tests, typecheck.
   Report results. Do not claim success without observing it.
4. **Offer to install the global `/bootstrap` command** if it is missing on this machine. With the
   user's approval, copy `bootstrap.command.md` (from this playbook folder) to
   `~/.config/opencode/commands/bootstrap.md` — on Windows,
   `%USERPROFILE%\.config\opencode\commands\bootstrap.md` — then tell them to restart opencode. Do
   not install it silently.
5. **Summarize** what was created, where, and how to use it.
6. **Tell the user to restart opencode** — config is loaded at startup and is not hot-reloaded.

### Final checklist

- [ ] Project classified as existing or greenfield; the matching branch followed.
- [ ] Scope questions answered and recorded.
- [ ] `ONBOARDING.md` written, every claim traceable to a file (or a greenfield starter).
- [ ] Primer written only if the user needed it.
- [ ] `AGENTS.md` concise and accurate; commands verified.
- [ ] `opencode.json` valid; permissions narrow, not widen.
- [ ] Commands/skills created only where they add value.
- [ ] Personal files gitignored (if requested).
- [ ] Build/tests run and results reported.
- [ ] Offered to install the global `/bootstrap` command if missing.
- [ ] User told to restart opencode.

---

## Appendix A — opencode facts (verify against <https://opencode.ai/docs> if unsure)

- **Rules**: `AGENTS.md` at the project root is auto-loaded into every session. Falls back to
  `CLAUDE.md` if absent. Global rules: `~/.config/opencode/AGENTS.md`. Commit-worthy for teams.
- **Extra instructions**: the `instructions` array in `opencode.json` auto-loads additional
  files (or URLs) into every session. Use sparingly — it costs context every time.
- **References**: `references` in `opencode.json` make external dirs/repos available on demand
  (advertised by name + description, loaded when relevant). Preferred over `instructions` for
  large docs. Local paths may be relative; git repos accept `owner/repo` shorthand.
- **Commands**: `.opencode/commands/<name>.md` (project) or `~/.config/opencode/commands/`
  (global). Frontmatter: `description`, optional `agent`, `model`, `subtask`. Body is the
  prompt. Placeholders `$ARGUMENTS`, `$1`…; shell output with `` !`cmd` ``; files with `@path`.
- **Skills**: `.opencode/skills/<name>/SKILL.md` (or global, or `.claude/skills`). Frontmatter
  `name` + `description` (the description gates when it is surfaced). Progressive disclosure.
- **Agents/subagents**: `.opencode/agents/<name>.md` (or global). Frontmatter `description`,
  `mode` (`primary`/`subagent`/`all`), `model`, `permission`. File body is the system prompt.
- **Permissions**: `permission` in `opencode.json`. Actions `allow` / `ask` / `deny`. Object
  syntax keys off tool input; **last matching rule wins**. Keys include `read`, `edit`, `glob`,
  `grep`, `bash`, `task`, `skill`, `webfetch`, `websearch`, `external_directory`, `doom_loop`.
  Defaults are permissive; `.env` reads are denied by default.
- **Config is not hot-reloaded.** Restart opencode after any config/agent/skill/command change.
- **Global config path**: `~/.config/opencode/` (not `~/.opencode/`).
- **Useful CLI**: `opencode --continue` / `-c`, `opencode run "..."`, `opencode --auto`,
  `opencode stats`, `opencode session list`, `opencode models`.

---

## Appendix B — Quality bar and anti-patterns

**Do**
- Prefer exact `file:line` evidence over paraphrase.
- Document silent-failure contracts explicitly (ID/name/schema mismatches).
- Note which changes need a full rebuild versus a hot reload.
- Keep generated/build artifacts out of the docs' "edit here" instructions.

**Don't**
- Duplicate the README or copy large source files into docs.
- Let `AGENTS.md` become a novel; push depth into `docs/`.
- Grant broad permissions (`"*": "allow"`) or auto-approve destructive commands.
- Edit generated/bundled files; always point at the source.
- Assume a command exists — read the build files to confirm it.
- Commit anything.

---

## Appendix C — Per-ecosystem discovery quick map

| Ecosystem | Build/test/lint sources | Entry points / registries | Notes |
|---|---|---|---|
| Node/TS | `package.json` scripts, lockfiles, `tsconfig.json`, webpack/vite configs | `src/index.*`, route/component registries | Check `engines`, workspace config, `externals` |
| Java/Gradle | `build.gradle(.kts)`, `settings.gradle(.kts)`, `gradle.properties`, wrapper | `*Hook`, `main`, service loaders | Multi-project `include(...)` reveals modules |
| Java/Maven | `pom.xml` (modules, plugins), `.mvn/` | `*Hook`, `main`, `META-INF/services` | Profiles change behavior |
| Python | `pyproject.toml`, `setup.cfg`, `requirements*.txt`, `tox.ini`, `pytest.ini` | `__main__.py`, `cli.py`, entry points | Test discovery patterns matter |
| Rust | `Cargo.toml`, workspace members, `build.rs` | `src/main.rs`, `lib.rs`, `bin/` | Feature flags change the graph |
| Go | `go.mod`, `Makefile` | `main.go`, `cmd/`, `internal/` | `go generate` steps may matter |
| .NET | `*.sln`, `*.csproj` | `Program.cs`, DI registrations | MSBuild targets |
| C/C++ | `CMakeLists.txt`, `configure`, `Makefile` | `main.*`, `src/`, `include/` | Out-of-source build dirs are generated; do not edit them |
| Plain scripts / no build system | shebang scripts, `justfile`, `Taskfile.yml`, `Makefile` | `bin/`, `scripts/` | Document how to run and test manually |
| Any | `Makefile`, `CMakeLists.txt`, `Dockerfile`, `docker-compose.yml`, `.github/workflows/*` | CI is a reliable "how to build" doc | Read CI before asking |

---

## Appendix D — Deliverables at a glance

| Artifact | Purpose | Loads |
|---|---|---|
| `docs/ONBOARDING.md` | Where everything is + reference walkthrough | On demand |
| `docs/PRIMER.md` | Teach a new stack via this repo | On demand |
| `AGENTS.md` | Standing instructions for every session | Automatically |
| `opencode.json` | References + permission fences | At startup |
| `.opencode/commands/*` | Repo workflow shortcuts | On invoke (`/name`) |
| `.opencode/skills/*` | Auto-surfaced task procedures | On match |
| `.gitignore` section | Keep personal files out of the shared repo | N/A |
