# Install & Usage

This folder bootstraps any repo you open in opencode: it tells the session how to understand the
codebase (or scaffold a brand-new project) and produce onboarding docs, an `AGENTS.md`, an
`opencode.json`, and workflow commands.

> **Prerequisites.** These files do nothing until **opencode is installed**. And `/bootstrap` does
> **not** exist until you copy `bootstrap.command.md` into the global commands folder and
> **restart opencode** (Option B). Until then, use Option A (paste or reference `BOOTSTRAP.md`). A
> bootstrap run can also offer to install the command for you.

## Contents

| File | Purpose |
|---|---|
| `README.md` | Start here — what to do on a new project (a two-step decision). |
| `BOOTSTRAP.md` | The full playbook (read this into a session, or install it as a command). |
| `bootstrap.command.md` | The same playbook formatted as a global opencode command. |
| `templates/` | Fill-in-the-blank artifacts: `AGENTS.md`, `ONBOARDING.md`, `PRIMER.md`, `opencode.json`, command files, a `.gitignore` snippet. |
| `INSTALL.md` | This file. |

---

## Option A — Use it immediately (no install)

1. Open opencode in the target repo.
2. Paste the contents of `BOOTSTRAP.md` into the prompt (or `@`-reference it if the path is
   accessible).
3. Say: *"Run the bootstrap playbook on this repo."*

If the file lives outside the repo, opencode may ask once for `external_directory` permission —
approve it for that path.

---

## Option B — Install as a global command (recommended)

This makes `/bootstrap` available in **any** repo.

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\opencode\commands" | Out-Null
Copy-Item ".\bootstrap.command.md" "$env:USERPROFILE\.config\opencode\commands\bootstrap.md" -Force
```

**macOS / Linux:**
```bash
mkdir -p ~/.config/opencode/commands
cp bootstrap.command.md ~/.config/opencode/commands/bootstrap.md
```

Then **restart opencode** (config is loaded at startup and is not hot-reloaded). In any repo,
type `/bootstrap`.

> **Keep the `opencode-repo-bootstrap` folder on disk.** Installing the command copies only
> `bootstrap.command.md`; `/bootstrap` locates the playbook folder by name at runtime and reads
> `BOOTSTRAP.md` and `templates/` from it. You can move the folder (e.g. to `~/repos` or
> `~/Downloads`), but if you delete it the command falls back to its condensed built-in procedure
> without the template files and won't work as designed.

---

## Option C — Install as a global skill (optional)

A skill is surfaced automatically when a task matches its description, rather than only when you
invoke a command.

Create `~/.config/opencode/skills/repo-bootstrap/SKILL.md`:

```markdown
---
name: repo-bootstrap
description: Use when asked to onboard, understand, or bootstrap a newly inherited repository.
---

<contents of BOOTSTRAP.md>
```

Restart opencode. It will be considered whenever you ask opencode to get oriented in a new repo.

---

## Verifying

1. Restart opencode.
2. Type `/` and confirm `bootstrap` is listed.
3. In a scratch repo, run `/bootstrap` and confirm the model begins with the Phase 0 scope
   questions rather than editing files immediately.

---

## Using this on a new PC (export)

1. Copy the entire `opencode-repo-bootstrap` folder to the new machine (e.g. its `Downloads`).
2. Install and authenticate opencode.
3. Either use Option A (paste `BOOTSTRAP.md`), or install the command with Option B.
4. Restart opencode.

The folder is self-contained; it does not depend on this machine's opencode configuration.

---

## Updating

`BOOTSTRAP.md` is the source of truth. If you change the workflow, update it, then re-copy
`bootstrap.command.md` (or regenerate it) so the global command stays in sync.
