# Machine overlay - desktop

Copy this file plus `profiles/desktop.md` constants into `%USERPROFILE%\.cursor\rules\machine.mdc` on this host (`alwaysApply: true`). Do not paste into Cursor User Rules (those sync).

- Prefer `Z:\code` paths on this host.
- Personal agent-rules clone under `$CODE_ROOT/github.com/AMDphreak/.forks/agent-rules` (or owned path); junctions/hardlinks are a temporary path hack only.
- Compose/watch via [dev-centr/agent-rules-manager](https://github.com/dev-centr/agent-rules-manager) (`agent-rules` engine + desktop UI).
- **Cursor Composer routing:** keep `$AGENT_RULES_PATH/.cursor/rules/cursor-composer-agent-routing.mdc` copied or junctioned into `%USERPROFILE%\.cursor\rules\` (`alwaysApply`). Detail: `general/cursor-composer-agent-routing.md`. Supersedes a loose `cursor-model-routing.mdc` if both exist — keep one file.
- **Cursor CLI delegation:** this PC is `I_am_devloper`, the host for delegated Cursor CLI runs. Default model is Composer 2.5 Fast (`composer-2.5-fast`); use Grok 4.7 Medium (`grok-4.7-medium`) when the edits need intelligence. CLI paths come from `CURSOR_CLI` / `CURSOR_CLI_INDEX` in `$CODE_ROOT/harness.md`. Detail: `general/cursor-cli-delegation.md`.
- **Project placement:** Antora chassis, `tgc`, and PowerToys work belong on this desktop, not the laptop. Detail: `general/personal-policies.md`.
