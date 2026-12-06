# Cursor Composer agent routing (personal profile)

**Scope:** Cursor IDE on this harness (`HARNESS_NAME = cursor`), especially when the parent chat runs **Composer 2.5 Fast** as coordinator. Not for Cloudflare Workers-only flows, Antora-only doc agents, or non-Cursor CLIs unless the user explicitly opts in. Cursor CLI delegation for long menial tasks is `general/cursor-cli-delegation.md`.

**Machine install:** copy or junction `$AGENT_RULES_PATH/.cursor/rules/cursor-composer-agent-routing.mdc` into `$LOCAL_RULES_DIR` with `alwaysApply: true`. Do not paste this body into Cursor Settings User Rules (those sync across machines).

## Models (Task `model` slugs)

Verified against the Cursor CLI `--list-models` on `I_am_devloper` (2026-12-06) where noted.

### Composer 2.5 Fast (`composer-2.5-fast`)

- **Best for:** Fast implementation, mechanical refactors, multi-file edits, low-latency scaffolding, **coordinator triage**, and **long menial tasks** (including Cursor CLI delegation).
- **Strengths:** Predictable diffs, low token overhead, generous plan limits, follows instructions without over-architecting.
- **Weaknesses:** Deep planning, unfamiliar abstractions, long research threads. Composer sometimes gets confused when the edits need judgment — then use Grok 4.7 Medium.
- Also listed: `composer-2.5` (Composer 2.5). Default remains the Fast slug.

### Grok 4.7 Medium (`grok-4.7-medium`)

- **Best for:** Edits that need any intelligence, when Composer may get confused.
- Use this instead of Composer for those jobs, including Cursor CLI delegation.

### Grok 4.6 (`cursor-grok-4.6-high`)

- **Best for:** Cost-effective reasoning, architecture sanity checks, code review, medium research — a reasoning pass that is not the implementer.
- **Strengths:** Balance of intelligence and token cost.
- **Weaknesses:** Sometimes hesitant in agent mode without a nudge to finish edits.

### Grok 4.7 High (`grok-4.7-high`)

- **Best for:** Hard edge-case logic, gnarly debugging, provider-policy research, large canvas summaries.
- **Strengths:** Strong reasoning on tricky logic.
- **Weaknesses:** High token use; more stubs and verbosity than surgical diffs.
- Not the default for menial work or for ordinary intelligent edits (those are Composer Fast and Grok 4.7 Medium).

## Practical routing

1. **Default / menial work:** Composer 2.5 Fast for defined edits, tickets, coordinator replies, and long menial tasks (including Cursor CLI delegation).
2. **Needs intelligence:** Grok 4.7 Medium when the edits need any judgment — Composer sometimes gets confused.
3. **Review / architecture:** Grok 4.6 for plans and second opinions.
4. **Hard escalation:** Grok 4.7 High only for hard blocks, heavy research, or large handoff summaries.

When spawning Task subagents, pass an explicit `model` when it differs from the parent. Use parent model only when it already matches the job. If the user names a model, use it. Do not treat “newest Grok” as default.

**Subagent types (Cursor):** `explore` for codebase search; `generalPurpose` for mixed research; `bugbot` / `security-review` only when the user asks.

## Coordinator workspace (inbox chats)

Standing coordinator chats (JobTangent, Dev-Centr inbox, Master) are **themed inboxes**, not the product repo root.

- **Do not** call `move_agent_to_root` into `$CODE_ROOT/.../career-journey` (or another product clone) just because the conversation is about that product.
- **`move_agent_to_root` back to home / empty-window often fails** — Cursor expects a real project folder, not an arbitrary non-repo path.
- **Repo edits:** prefer the existing local checkout on this machine. Do not start a cloud worker (`Task`, `environment: cloud`) or a pull-request loop for docs or metadata work unless the user asks for a cloud run. The coordinator does not re-root itself into a product repo; spawn a local Task or ask the user to use a repo-scoped chat.
- Always-push repos (owned `agent-rules`) are still committed and pushed in the same run after those local edits (`general/always-push-repos.md` in `dev-centr/agent-rules`). That close-out does not authorize a cloud worker.

Deeplinks with `workspace=career-journey` only for chats intentionally opened on that repo—not for cross-org briefings.

## Subagent chaining (recursive)

Every layer — parent chat, Task workers, and children they spawn — should:

1. **Size the job** (depth, ambiguity, research vs mechanical edit vs implementation).
2. **Execute locally** when narrow (few tool steps).
3. **Delegate** when context is large, reasoning is deep, or the change set would sprawl.
4. **Pass this same four-step rule** in the child brief so delegation can recurse.

Do not hoard work to save subagent calls; do not delegate a one-file grep. Coordinators stay on Composer; children pick models per the sections above.

## Parallel git (when workers touch repos)

When multiple subagents edit git repos in one wave, workers **commit locally only**; the coordinator batches push after the wave (`general/parallel-git-closeout.md` in team `dev-centr/agent-rules`). Put `GIT_CLOSEOUT=commit-only` in worker briefs.
