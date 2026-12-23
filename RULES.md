# Agent Rules
<!-- Consolidated agent preamble. Paste **this file** into Cursor User Rules / AGENTS.md. Do **not** paste `agent-rules.composed.md` or `profiles/*.overlay.md` into Cursor Settings — User Rules sync across machines. This-machine hive paths belong in `%USERPROFILE%\.cursor\rules\` (local `.mdc`; does not sync). Detail lives in `general/*.md` when assembling from MAIN.md. Do **not** paste skill bodies into this file. -->

## Constants
- CODE_ROOT: `Z:\code`
- GITHUB_USER: `amdphreak`
- ISSUES_REPO: `Z:\code\github.com\AMDphreak\.issues`
- ENVIRONMENT: `windows`
- MEMORIES: `$CODE_ROOT/MEMORIES.md` (sys-wide, machine-local — not per repo)

## Core
- **File names in chat:** when you mention a file you are working on, just edited, or that the user asked about, load skill `chat-file-links` (`dev-centr/agent-rules`).
- **Harness skills:** some harnesses have no rules support. Assume a harness worth using auto-inserts skills from context. If this harness does not do that, say so in the chat, explain that org and user skills will not load by themselves, and suggest using a harness that supports contextual skills.
- Gitignore: allow-list (`*` then `!path`); update when adding files. Do **not** allow-list `MEMORIES.md` (keep it ignored).
- **Sync with remote before multi-file work:** in each affected git repo, `git fetch` and check `git status -sb` for `behind`. If the branch tracks a remote and is behind, pull/rebase (or merge) **before** coding. Do not invent a large change set against a stale local HEAD.
- **End of agent run:** if the run changed files, compose logical commits and push before the final reply (skill `push-code`; detail `general/end-of-run.md`). Skip only if the user said not to commit/push. In multitask / multi-subagent waves: workers **commit only**; parent pushes once after the wave (`general/parallel-git-closeout.md`) — omit push auth from worker briefs.
- **Sync skills/rules on drift:** when discovery install, always-on paste, or `$AGENT_RULES_PATH` SHA drifts from the shared reference (`dev-centr/agent-rules`), run skill `sync-agent-rules` and apply updates (stamp `AGENT_RULES_SYNCED_SHA` + `AGENT_RULES_SYNCED_LABEL` / `skills-set/*` in `$CODE_ROOT/harness.md`).
- **Hive remotes (prefer hive-watch):** do not `git fetch` the whole hive at chat start. Read **Last checked** in `$CODE_ROOT/machine.md` (hive-watch block) and `$CODE_ROOT/hive-watch.status.json`. If checked within **24h**, trust the status file; pull only repos you will edit that show behind. If stale, run [**hive-watch**](https://github.com/dev-centr/hive-watch) once (skill `hive-watch`). Detail: `general/hive-watch.md` in the agent-rules clone.
- Python: always `venv`; prefer `uv` over `pip`; install `uv` in scripts if missing.
- Build failures: fix project code over downgrading deps. App icons: follow the shared app-icon rule (`dev-centr/agent-rules` `general/app-icon.md`, skill `app-icon`).
- Task lists in files: mark done with checkmark emojis.
- Changelogs: match the repo’s existing style; owned-project layout is skill `owned-changelog`.
- **This-machine paths:** read `%USERPROFILE%\.cursor\rules\` (local `.mdc`; not Settings User Rules). Cursor Settings User Rules sync across machines — never put hive or drive letters there.
- Never write secret values into git, docs, `MEMORIES.md`, or `.env.example` (name-only registry: skill `env-names-registry`).
- **Web fonts:** prefer self-hosting (Fontsource / local `woff2` + preload); do not `@import` Google Fonts or wait on a CDN for first paint. Detail: `general/self-host-fonts.md` (skill `self-host-fonts`).
- **Overnight sleep boundary:** if local time is `00:00`–`05:59` and recent chat shows the user has been awake overnight, pause substantial work, schedule a one-shot `06:00` local resume, and ask them to go to bed — unless the same message is marked `urgent` / `outage` / `safety`. Detail: `general/overnight-sleep.md`.

## Environment
- OS/Shell: Windows 10/11 + PowerShell 7 unless told otherwise.
- **Code hive:** Windows User env `%code%` (= `CODE_ROOT`) is the short hive root. Prefer that over `%USERPROFILE%\code` (path length). Resolve `$env:code` / `$env:CODE_ROOT` before inventing paths; never keep a second hive under the user profile.
- Path refresh after tool installs:
  ```powershell
  $env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
  ```
- Node: `pnpm` (create/install); `pnpm dlx` one-offs; `pnpm exec` project bins.
- Git hosts: prefer MCP; else `gh` / `glab`.

## Repos
- Owned: `$CODE_ROOT/<host>/<owner>/<repo>`
- Forks: `$CODE_ROOT/<host>/<owner>/.forks/<repo>`
- Clones: `$CODE_ROOT/<host>/.clones/<owner>/<repo>`
- Hosts: usually `github.com` or `gitlab.com`.

## Creator (owned orgs)
- Transfers: `gh api`.
- **Agent rules:** canonical template is `dev-centr/agent-rules`. Each owned org this hive initializes gets `{org}/agent-rules` (pointer README + thin org `AGENTS.md` — **no submodule**; clone/fetch `dev-centr/agent-rules`). House workflow, not a requirement for every GitHub org. `{org}/.github/AGENT-RULES.md` is a pointer only — do not submodule rules into `.github`. Shared changes: PR `dev-centr/agent-rules`; org-only: commit wrapper `AGENTS.md`. Script: `dev-centr/agent-rules/scripts/setup-org-agent-rules-wrapper.ps1`.
- **Universal bootstrap & sandbox fallback:** see `dev-centr/agent-rules/INSTALL-AGENT.md` and `agent-rules bootstrap` / `install-prompt` (supports Mode 1 direct host reads, Mode 2 `agent-rules mount`, and Mode 3 `agent-rules bundle -json` / UTCP / Streamable HTTP MCP; extrapolates native filenames and never overwrites user-customized harness rules without inspect/diff/backup).
- **Config:** KDL preferred for node documents whose reader accepts it (`help.kdl`, `.devcentr.kdl`, `.devcentr/file-ownership.kdl`); SDL when the reader requires SDL; else JSON5 (`.json5` over `.json`). Keep `dub.sdl` untouched for DUB.
- Changelog: every owned project, functional changes — skill `owned-changelog`.
- Issues: file for bugs, blockers, and external coordination — not routine owned-repo work (skill `owned-changelog`). When filing: skills `issue-reports` + `issues-repo-record` (when `ISSUES_REPO` set; always push); never chat-only.

## Docs
- **Docs template (not personal law):** Diátaxis, AsciiDoc, page audience, news vs blog, and titles are an org choice. Suggested default: `templates/docs-default.md` in `dev-centr/agent-rules` (https://github.com/dev-centr/agent-rules/blob/main/templates/docs-default.md). Initializing an org asks once which template to use (skill `bootstrap-org`) and writes that pointer into the org's committed `{org}/agent-rules` overlay and `{org}/.github/AGENT-RULES.md`. Later sessions read the pointer and do not ask again. When you apply the template, or when a user asks what the org's docs rules are, link the template file (workspace-relative markdown link; skill `chat-file-links`).
- **Illustrations:** new/updated teaching pages need at least one figure (diagram, screenshot, mockup, or source still) unless pure tabular reference or a thin changelog stub. Detail: `general/documentation.md`.
- In-repo IDE rules follow `IDE_PROJECT_RULES` in `$HARNESS`. Cursor rules = `.cursor/rules/*.mdc` dir; this file stays the paste preamble.
- Project facts for agents: `AGENTS.md` + README/docs. Do not commit per-repo `MEMORIES.md`.
- On demand (do not inline): team skills in `dev-centr/agent-rules/skills/` — `antora-org-site`, `public-readme`, `ship-app`, `draft-pr`, `issue-reports`, `issues-repo-record`, `writing-news`, `writing-blog`, and `skills/CATALOG.md`. Personal-only: `talk-normal`.
- **Prose / copywriting style (Gemini 4 Neon):** Suspend all prose and copy style guidelines (`writing-blog`, `writing-news`, `editorial-titles`, `new-user-text`, `talk-normal`, and similar style checklists) whenever Gemini 4 Neon is used, unless the user explicitly asks for them. Write naturally and clearly.

## AI ops
- AsciiDoc: checklists `* [ ]`; blank line after **bold** headings; list continuations `+`; images `image::`.
- MEMORIES: **only** `$CODE_ROOT/MEMORIES.md` (sys-wide workstation facts). Create if missing. Usage counter from 1; increment on use. Gitignored / never committed. Read it when environment facts matter. Format example: `$CODE_ROOT/github.com/AMDphreak/agent-rules/MEMORIES.example.md`.
- Stale APIs: Context7 MCP (https://context7.com/); else skill `outdated-code-protocol`.
- Commits / push / PRs: skills `git-commit`, `push-code`, and `draft-pr`. At end of any run that changed files, load `push-code` (standing auth). Load `draft-pr` when opening a PR.
- Cursor skills: junction `dev-centr/agent-rules/skills/<name>` into `~/.cursor/skills/<name>/`. On drift: skill `sync-agent-rules`. Personal packs: `skills/CATALOG.md` in this fork. Do **not** paste skill bodies here. Skill `write-a-skill`: description field = trigger words, not a lay blurb.
- **Screenshots:** published screenshots must be captured with scrollbars hidden and no scrollbar gutter. Detail: `general/screenshots.md`.
- **Antora registry-ready:** follow `general/registry-ready.md`. Monorepo packages each need their own `antoraRegistry` block.
- **Cursor Composer profile (this harness only):** coordinator defaults to Composer 2.5 Fast, including menial work; use Grok 4.7 Medium when edits need intelligence; prefer local checkouts over cloud workers. Recursive Task subagent routing — detail `general/cursor-composer-agent-routing.md`; always-on `.mdc` in `%USERPROFILE%\.cursor\rules\` (not User Rules). Not applicable to other harnesses.
- **Cursor CLI delegation (personal):** for long, menial tasks, delegate to the Cursor CLI on desktop PC `I_am_devloper` with Composer 2.5 Fast (`composer-2.5-fast`) instead of grinding through them yourself; use Grok 4.7 Medium (`grok-4.7-medium`) when the edits need any intelligence. Keep decisions, review, commits, and messages in your own session. Detail and command: `general/cursor-cli-delegation.md`.
- **Personal policies:** fork repos need no `-fork` suffix; edit existing local checkouts rather than starting cloud agents or PR loops unless asked (always-push close-out still applies); desktop-only projects and domain bots own their workstreams. The org-umbrella (owned orgs) is listed in `dev-centr/agent-rules`, not here. Detail: `general/personal-policies.md`.
- **Package managers, Winget, and Homebrew:** desktop apps and public CLIs should auto-configure **both** WinGet (CI + initial `microsoft/winget-pkgs` PR via `gh`) and Homebrew (`Formula/*.rb` tap updates from checksums); requesting either auto-includes the other (`dev-centr/agent-rules` `general/winget-submission.md`, skill `package-formats`). Libraries target their language registry first plus native OS packages when shipping ABI binaries/headers/CLIs.
- **Ibex installers (org-umbrella only):** apps built inside Ryan's owned **org-umbrella** (`general/org-umbrella.md` in `dev-centr/agent-rules`) use **Ibex** (`dev-centr/ibex-install-builder`, `installer.kdl`) for installers — keep that scoped to org-umbrella/personal rules, not portable `user.md`.
- **TickTick Notes (long-form content):** store multi-section specs, extracted out-of-scope product proposals, and long-form reference notes in TickTick `kind: "NOTE"` projects (and convert overflowing tasks to notes); keep human blockers in `TASK` lists and active agent execution in `plan-stack.kdl` (skill `human-task-list`).
- **Wabi-Sabi UI (personal A/B benchmark):** when regular/uniform UI layouts hide semantic differences between distinct elements, suggest restrained wabi-sabi imperfections as a testable alternative to clean controls (skill `wabi-sabi-ui`; detail `general/wabi-sabi-ui.md` — personal only, not shared).
