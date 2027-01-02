# opencode Repo Bootstrap

A portable playbook that tells an opencode session how to **get oriented in a repo** and set up
durable tooling around it: onboarding docs, a language primer, an `AGENTS.md`, an
`opencode.json`, and workflow commands.

It works for **two kinds of projects**:

- an **existing codebase** you have inherited, and
- a **brand-new / near-empty project** you are starting.

**Start here. This README tells you what to do; `INSTALL.md` covers one-time setup and moving to a
new machine.**

---

## Installation Summary

| Machine has `/bootstrap`? | Project | What to do |
|---|---|---|
| Yes | Existing codebase | Open opencode in the project → `/bootstrap`. |
| Yes | Brand-new project | Open opencode in the project → `/bootstrap` (it asks your stack). |
| No | Existing codebase | Install it once (`INSTALL.md`) **or** use the fallback, then as above. |
| No | Brand-new project | Install it once (`INSTALL.md`) **or** use the fallback, then as above. |

> **Keep the downloaded `opencode-repo-bootstrap` folder.** Installing the `/bootstrap` command
> copies only the command prompt; at runtime it searches the disk for this folder and reads
> `BOOTSTRAP.md` and `templates/` from it. You can move it (for example into `~/repos` or
> `~/Downloads`), but if you delete it the command falls back to its condensed built-in procedure
> without the template files and won't work as designed.

### Case A — `/bootstrap` installed + existing codebase

1. `cd` into the repo root.
2. Run `opencode`.
3. Type `/bootstrap`.
4. Answer Phase 0: say it's an existing codebase, your goal, which stacks you're new to, which artifacts, docs in-repo vs outside, gitignore, walkthrough depth.
5. It presents a plan → approve.
6. It runs recon → architecture map → traces a reference unit → writes `docs/ONBOARDING.md`, optional `docs/PRIMER.md`, `AGENTS.md`, `opencode.json`, and `.opencode/commands/`. It may ask permission to run the build/tests.
7. Restart opencode if it created `opencode.json`/commands (config isn't hot-reloaded).
8. Done — future sessions auto-load `AGENTS.md`.

### Case B — `/bootstrap` installed + brand-new project

1. Create the project folder (empty is fine), `cd` into it, run `opencode`.
2. Type `/bootstrap`.
3. Answer Phase 0: say it's brand-new, give the intended stack and what the project will do, plus artifacts/docs/gitignore.
4. Approve the plan.
5. It skips recon/tracing (nothing to analyze), proposes a starter layout, and scaffolds `AGENTS.md`, `opencode.json`, lightweight starter `docs/ONBOARDING.md`, and starter/placeholder commands.
6. Restart opencode to load the new config.
7. Later, once there's real code, run `/bootstrap` again (or just ask) to generate the full onboarding docs and traces. Same command, now it treats it as existing.

**Tip:** if you want VCS-aware behavior, `git init` before running.

### Case C — No `/bootstrap` + existing codebase

1. Install/authenticate opencode.
2. Copy the `opencode-repo-bootstrap` folder to the machine (e.g. Downloads).
3. Pick one:
   - **Install the command (recommended):** copy `bootstrap.command.md` to `~/.config/opencode/commands/bootstrap.md`, restart opencode → now it's Case A. On Windows the path is `%USERPROFILE%\.config\opencode\commands\`.
   - **Skip installing (fallback):** `cd` into the repo, run `opencode`, then either
     - reference the file: `@C:\...\opencode-repo-bootstrap\BOOTSTRAP.md` + "Run the bootstrap playbook on this repo.", or
     - open `BOOTSTRAP.md` and paste its contents into the prompt.
4. If the file is outside the project, opencode may ask once for `external_directory` permission — approve it.
5. Answer Phase 0 (existing codebase), approve, get the same output as Case A.
6. Optional: at the end, ask it to install the global `/bootstrap` command so future projects are easier.

### Case D — No `/bootstrap` + brand-new project

Same machine mechanics as Case C, plus the project mechanics of Case B:

1. Install/authenticate opencode; copy the folder over.
2. Either install the command (then it's Case B) or use the fallback.
3. `cd` into the new project, run `opencode`; reference/paste `BOOTSTRAP.md` with "Run the bootstrap playbook on this repo."
4. Answer Phase 0: brand-new, intended stack/purpose, artifacts.
5. Approve; it scaffolds the lighter setup; restart opencode.
6. Re-run later when there's code.

---

## Where to run it from

- **Launch opencode from the project root** — the command and the playbook both act on opencode's
  current working directory.
- **Do not launch it from this Downloads/bootstrap folder** — that would target the wrong
  directory.
- This folder is only where the playbook *lives*; the project is what it *changes*. `/bootstrap`
  needs no path.

---

## One-time setup / new machine

See `INSTALL.md`. Summary:

- **Enable `/bootstrap`** — copy `bootstrap.command.md` into
  `~/.config/opencode/commands/bootstrap.md`, then **restart opencode**.
- **Move to another PC** — copy this whole folder over, install/authenticate opencode, then either
  install the command or use the fallback above.
- You can also skip installing entirely; the fallback works without the command. A bootstrap run
  can offer to install it for you.

---

## What you get after a bootstrap run

Depending on what you approve, and whether the project is existing or brand-new:

- `docs/ONBOARDING.md` — repo map, build pipeline, a reference-unit walkthrough, data-flow trace
  (lighter for brand-new projects, regenerable later).
- `docs/PRIMER.md` — a primer for a stack you're new to (skipped if not needed).
- `AGENTS.md` — concise standing context for every future session.
- `opencode.json` — on-demand `references` and conservative permission fences.
- `.opencode/commands/` — repo-specific workflow commands.
- A `.gitignore` section, if you asked for the personal files to stay out of the shared repo.

---

## Files in this folder

| File | Purpose |
|---|---|
| `README.md` | This file — start here. |
| `BOOTSTRAP.md` | The full playbook (the source of truth). |
| `bootstrap.command.md` | The playbook formatted as the global `/bootstrap` command. |
| `INSTALL.md` | One-time setup and new-machine export instructions. |
| `templates/` | Fill-in-the-blank artifacts the session copies from. |

---

## Notes

- **Don't paste this README into the prompt** — it is instructions for you. Read it, then run the
  one command above.
- **Run it in the project, not in this folder** — the bootstrap acts on opencode's current working
  directory.
- **Restart opencode** after installing the command — config is loaded at startup and is not
  hot-reloaded.
- The playbook works **read-only until you approve a plan**, and it asks scope questions before
  writing anything.
- It is **stack-agnostic**: the ignition-module work was the worked example, but it applies to any
  language or project type and discovers the stack from the repo.
- `BOOTSTRAP.md` is the source of truth. If you change the workflow there, re-copy
  `bootstrap.command.md` so the global command stays in sync.
