# Personal policies (Ryan-specific)

Facts and preferences that belong to Ryan and cannot be generalized into developer-agnostic guidance. Generic versions live in `dev-centr/agent-rules`; do not copy them here.

These personal defaults also apply when the work is in the **org-umbrella** (the set of GitHub orgs this hive owns). That list lives in `dev-centr/agent-rules` `general/org-umbrella.md`, not in this overlay. This file is not the org-umbrella.

## Org-umbrella installers, distribution, and TickTick Notes

- **Ibex installers (org-umbrella only):** Applications inside Ryan's owned org-umbrella use **Ibex** (`dev-centr/ibex-install-builder`, `installer.kdl`) to produce native installers — do not export this as a universal mandate in portable `user.md`.
- **WinGet <-> Homebrew mutual pairing & initial WinGet PR:** Any shippable desktop app or CLI (unless standalone-only/web/internal) configures WinGet CI (`WINGET_TOKEN` + automatic initial `microsoft/winget-pkgs` PR via `gh`) AND Homebrew tap CI together (`dev-centr/agent-rules` `general/winget-submission.md`). Libraries use their ecosystem registry first plus OS packages on Linux/macOS/BSD when shipping headers, shared libraries, or CLI binaries.
- **TickTick Notes (`kind: "NOTE"`):** Long-form notes, architectural syntheses, and split-out product ideas belong in TickTick `NOTE` lists rather than action checklists.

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
| FreeCLI (formerly OpenShellOrg) | Org tasks, docs deployment (docs.freecli.org), and bash/zsh shell companion work |
| Rundock | Rundock |
| HCI Nerdz | hci-nerdz |
| FTN Site | ftn-site |
| JobTangent Career App | JobTangent Career App |
| PowerToys | PowerToys fork |
| Docs person | DevCentr docs hub UX |
| Grok Rules | agent-rules skill library |

## Style-enforcement sweep (2026-12-12)

On 2026-12-12, Ryan's owned orgs and AMDphreak's non-fork repos were swept for automated code-style enforcement (the shared rule is `dev-centr/agent-rules` `general/no-style-enforcement.md`). The only enforced check found was `cargo fmt -- --check` in `antora-supplemental/dprint-plugin-asciidoc`. It was removed on the local branch `agent/disable-style-enforcement` in that repo, which has not been pushed.

Known leftovers Ryan has not decided on:

- `editor.formatOnSave` in committed `.vscode/settings.json` files, for example `AMDphreak/bigrpic.com`, `FoodTruckNerdz/docs`, `FoodTruckNerdz/food-truck-api`, `dev-centr/docs`, `dev-centr/vibrato`, `dev-centr/templates`, and `dev-centr/msi-generator`.
- `format:check` package scripts (`dprint check`) that no CI job or hook calls, in `HCI-Nerdz/docs`, `Desktop-Tooling/docs`, `Desktop-Tooling/Desktop-Tooling.github.io`, `FreeCLI/docs`, and `antora-supplemental/antora-ai-help-extension`.
- `gitlab.com/AMDphreak/antora`'s GitLab CI, which runs Biome formatting (`npm run tidy`) and fails on any diff. It looks like upstream Antora's code, so it was left alone.

## Already covered in the generic layer (do not duplicate here)

- Shared shim folder for registering CLIs on Windows instead of mutating `PATH`: `dev-centr/agent-rules` `user.md` (CLI shims), skill `cli-shims`, `general/cli-shims.md`. This machine's shim layout is recorded in `$CODE_ROOT/harness.md`.
- AgentWorkspace scratch-pad layout: `user.md` (Agent workspace), `general/agent-temp.md`, skills `agent-temp`, `agent-workspace-global`, `agent-workspace-migrate`.
- Changelog inside Antora docs in any repo with Antora: skill `owned-changelog`. This fork has no Antora component, so its changelog stays at the repo root.
- Rundock for every server: `user.md` (Every server), `general/service-manager.md`. DevCentr project management on GitHub Projects until Linear: `AGENTS.md`.
- Dev-Centr product behavior stays in `dev-centr/devcentr-agent-rules`, not here.
