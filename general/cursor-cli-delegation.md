# Cursor CLI delegation for long, menial tasks (personal)

**Adopted:** 2026-12-05. **Revised:** 2026-12-06. **Scope:** any agent (any harness) working for Ryan, including work in the **org-umbrella** (the set of owned GitHub orgs listed in `dev-centr/agent-rules` `general/org-umbrella.md`). The Cursor CLI lives on his desktop PC `I_am_devloper` (profile `desktop`), so that is where the delegated run happens.

## Rule

For a **long, menial task**, delegate it to the Cursor CLI on `I_am_devloper` using **Composer 2.5 Fast** (`composer-2.5-fast`) instead of grinding through it yourself.

Use **Grok 4.7 Medium** (`grok-4.7-medium`) when the edits need any intelligence — Composer sometimes gets confused.

- **Long, menial:** many repetitive steps, mechanical edits across many files, bulk renames or reformatting, inventories, log or transcript sweeps, scripted checks. Not: design decisions, anything touching secrets, or anything externally visible.
- Keep deciding, reviewing, committing, pushing, and messaging people in your own session. The delegate edits files and reports; you verify the diff and test output before you call the work done (`general/quota-aware-delegation.md` in `dev-centr/agent-rules`).
- If you are not on the desktop, reach it through whatever remote-shell door your harness has to `I_am_devloper` (for Grok Bot: the Shell tool with the desktop's `machineId`).

## Command (verified on `I_am_devloper`, 2026-12-06)

Use the house driver in the team clone. It calls the CLI's own `node.exe` and `index.js`, because the `agent` / `cursor-agent` shims pass through `cmd.exe` and cut a multi-line prompt at the first line break.

```powershell
powershell -NoProfile -File <dev-centr/agent-rules>\skills\model-style-profiles\cursor-agent.ps1 `
  -Model composer-2.5-fast `
  -Workspace <repo-or-folder> `
  -Prompt "<self-contained task brief>"
```

For work that needs any intelligence, pass `-Model grok-4.7-medium` instead.

- Add `-DryRun` first to print the exact command without running it.
- The driver runs `<CURSOR_CLI> <CURSOR_CLI_INDEX> -p --output-format text --model <slug> --workspace <dir> --trust`. `CURSOR_CLI` and `CURSOR_CLI_INDEX` come from `$CODE_ROOT/harness.md` (never committed). It adds `--force` only when you pass `-Force`.
- **Model slugs:** use a slug from `& <CURSOR_CLI> <CURSOR_CLI_INDEX> --list-models`. On 2026-12-06 the Composer family was `composer-2.5` (Composer 2.5) and `composer-2.5-fast` (Composer 2.5 Fast). The Grok 4.7 family included `grok-4.7-medium`. Re-list before relying on a slug.
- Sign the CLI in with skill `cursor-session-sync` if it reports a login error. Never put an API key in a command line you will log.
- The brief must stand alone: goal, files or folders, the exact change, what "done" looks like, and "do not commit, push, or touch files outside the workspace".
