# Personal policies (Ryan-specific)

Facts and preferences that belong to Ryan and cannot be generalized into developer-agnostic guidance. Generic versions live in `dev-centr/agent-rules`; do not copy them here.

These personal defaults also apply when the work is in the **org-umbrella** (the set of GitHub orgs this hive owns). That list lives in `dev-centr/agent-rules` `general/org-umbrella.md`, not in this overlay. This file is not the org-umbrella.

## Forks

A fork does not need a `-fork` suffix in its repo name: the owner prefix (for example `AMDphreak/`) already namespaces it. Applies to new forks and renames; do not rename an existing fork just to apply this. Hive folder placement is unchanged (`general/folder-schema.md` in `dev-centr/agent-rules`: `.forks/<repo>`).

## Local-first edits

When a checkout of the repo already exists on Ryan's machine, edit it in place. Do not start a cloud agent, and do not run a pull-request loop, for docs or metadata work unless he asks for a cloud run.

This does **not** override always-push close-out. Owned `agent-rules` repos, and any other repo marked always-push, are still committed and pushed in the same run after those local edits (`general/always-push-repos.md` in `dev-centr/agent-rules`).

## Where projects live (desktop vs laptop)

- **Desktop PC `I_am_devloper`** (`profiles/desktop.md`, `CODE_ROOT = Z:\code`): the desktop-only projects below. Do not start them on the laptop, and do not assume a `Z:` drive there.
- **Laptop** (`profiles/laptop.md`, `CODE_ROOT = C:\code`, user profile `rjamd`): a separate machine.

### Desktop-only projects

Sourced from Ryan's instruction (2026-12-06) and from repos this desktop already holds. This list changes; when it disagrees with what Ryan says now, he wins. Only entries with a source are listed.

| Project | Notes | Source |
| --- | --- | --- |
| Antora chassis | `antora-supplemental/antora-ui-chassis` and related Antora chassis work | Ryan, 2026-12-06; checkout on this desktop |
| `tgc` | `dlang-supplemental/tgc` | Ryan, 2026-12-06; checkout on this desktop |
| PowerToys | Ryan's PowerToys fork and related work | Ryan, 2026-12-06 |

## Domain bots own their workstreams

Ryan runs separate domain assistant bots. Route continued work to the owner instead of absorbing it into an unrelated chat. This roster changes; when it disagrees with what Ryan says now, he wins.

| Bot | Owns |
| --- | --- |
| Antora | Antora extension registry, chassis, UiBus, and related threads |
| D Lang | dlang-supplemental libraries, for example shell-colorizer, dew/dui, tgc |
| DevCentr Command Center | The Command Center app and its essay |
| OpenShellOrg / FreeCLI | Org tasks, docs deployment (docs.opensh.org), and bash/zsh shell companion work |
| Rundock | Rundock |
| HCI Nerdz | hci-nerdz |
| FTN Site | ftn-site |
| JobTangent Career App | JobTangent Career App |
| PowerToys | PowerToys fork |
| Docs person | DevCentr docs hub UX |
| Grok Rules | agent-rules skill library |

## Already covered in the generic layer (do not duplicate here)

- Shared shim folder for registering CLIs on Windows instead of mutating `PATH`: `dev-centr/agent-rules` `user.md` (CLI shims), skill `cli-shims`, `general/cli-shims.md`. This machine's shim layout is recorded in `$CODE_ROOT/harness.md`.
- AgentWorkspace scratch-pad layout: `user.md` (Agent workspace), `general/agent-temp.md`, skills `agent-temp`, `agent-workspace-global`, `agent-workspace-migrate`.
- Changelog inside Antora docs in any repo with Antora: skill `owned-changelog`. This fork has no Antora component, so its changelog stays at the repo root.
- Rundock for every server: `user.md` (Every server), `general/service-manager.md`. DevCentr project management on GitHub Projects until Linear: `AGENTS.md`.
- Dev-Centr product behavior stays in `dev-centr/devcentr-agent-rules`, not here.
