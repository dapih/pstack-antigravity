# pstack in Antigravity

pstack skills are authored with Cursor names. In Antigravity (CLI, Desktop App, and IDE), read this file once per session before following a skill, then map every Cursor name using the tables below. `<pstack>` means the installed plugin root folder that holds `skills/`, `agents/`, `rules/`, and `docs/` (workspace `.agents/plugins/pstack/` or global `~/.gemini/config/plugins/pstack/`). If a Cursor field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

## Tools

| Cursor | Antigravity |
| --- | --- |
| `Task` | Use `invoke_subagent` by default (`TypeName`, `Role`, `Prompt`, optional `Model`, `Workspace`). When a workflow requires explicit cross-vendor model pinning (`/arena` runners & Phase C cross-judge, `/interrogate` reviewers, or an explicit cross-vendor pin in `~/.gemini/config/pstack-models.md`), use Antigravity's built-in `swarm` tool (`swarm{action:"models", all:true}` then `swarm{action:"add", name, model, workspace, brief}`) and clean up with `swarm{action:"kill"}` after landing diffs. For large code-driven fan-out/pipelines, `run_workflow` may also be used. |
| `AskQuestion` | `ask_question` when running interactively (`questions: [{question, options, is_multi_select}]`); otherwise ask in plain text. |
| Open a todolist, or copy steps into the todolist tool | `update_steps` when carrying out a multi-step plan (3+ steps), paired with `update_focus` for live phase status; otherwise keep progress concise in your reply. |
| Run another pstack skill (`/name` or "the **name** skill") | `read_file` on `<pstack>/skills/<name>/SKILL.md` and follow it. The `swarm` skill is renamed to `pstack-swarm` (`<pstack>/skills/pstack-swarm/SKILL.md`) so it never collides with Antigravity's built-in `/swarm` command or `swarm` tool. When telling the user to type a command, write `/<name>` (or `/pstack:<name>`). |
| `Grep`, `Glob` | `run_command` with `rg` / `find` (on Windows PowerShell, `rg` or `Select-String` / `Get-ChildItem`). |
| `Read`, `Edit`, `Write` | `read_file`, `edit_file`, `write_file`. |
| `/loop` | Use Antigravity's `schedule` tool (`DurationSeconds` for one-shot wait, `CronExpression` for recurring cron), Antigravity's built-in `automation` skill for fresh-session recurring schedules, or suggest `/goal` for long-running loops. Never use shell `sleep` as a timer. |
| `create-skill` | Read Antigravity's built-in `agy-customizations` skill (`docs/skills.md`) or `plugin` skill and author `skills/<name>/SKILL.md` directly. |
| `Plan Mode`, `Custom Modes` | Antigravity has `/plan` for planning, but no Cursor Custom Modes (`Option+Enter` persistent skill mode). Invoke `/poteto-mode` per task or keep it active in the current thread. |
| `Project worker` | Map to an isolated `invoke_subagent` worker (`TypeName: "poteto-agent"` or `"self"`, `Workspace: "share"` or `"branch"`), or a `swarm` worker when model pinning is needed. |

## Subagent fields

| Cursor | Antigravity (`invoke_subagent` / `swarm`) |
| --- | --- |
| `subagent_type: generalPurpose` | `TypeName: "self"` |
| `poteto-agent`, `comment-sicko` | `TypeName: "poteto-agent"`, `TypeName: "comment-sicko"`. Note: in Antigravity `agents/poteto-agent.md` uses `model: inherit` (not Opus 5.5), so `poteto-mode`'s remark `"because poteto-agent defaults to Opus 5.5"` does not apply. |
| `readonly: true` | `TypeName: "research"` (enforced read-only sandbox with no network and no MCP servers). When both `subagent_type: generalPurpose` and `readonly: true` are specified (e.g., the `how` skill), **`readonly: true` takes precedence**. If the task needs MCP tools or network access, use `TypeName: "self"` and instruct the subagent not to edit files, then check `git status` afterward. |
| `readonly: false` | `TypeName: "self"` or `"poteto-agent"`. |
| `environment: "cloud"` | `Workspace: "share"` or `Workspace: "branch"` (local worktree/clone isolation; same values apply to `swarm{workspace:...}`). |
| `environment: "local"` | `Workspace: "inherit"` (or omit). |
| `cloud_base_branch: <b>` | Instruct each worker at the top of `Prompt` / `brief` to fetch without updating shared remote-tracking refs and branch off `FETCH_HEAD` (`git fetch --refmap= origin <b> && git switch -c <unique-worker-branch> FETCH_HEAD`) instead of checking out `<b>` directly, so remote-only pushed branches resolve and parallel `Workspace: "share"` worktrees never collide on `refs/remotes/origin/<b>` locks or the same branch. |
| `run_in_background: true` | Omit (`invoke_subagent` and `swarm` run asynchronously in the background by default and notify on completion; never poll). |
| `resume` | Call `send_message` with the existing subagent's `conversationId` (or `post_message` in `swarm`), or spawn a fresh worker with the prior result in its prompt. |
| `file_attachments` | Include the absolute file paths in `Prompt` (for `browser` subagent uploads/references, stage under `<artifact-dir>/browser_sandbox/`). |

**Do not confuse `pstack-swarm` with Antigravity's `swarm` tool.** For routine `pstack-swarm` slices without cross-vendor model pins, use `invoke_subagent` (or `run_workflow`). Reserve Antigravity's `swarm` tool for explicit cross-vendor model pinning (`/arena`, `/interrogate`, or explicit cross-vendor overrides in `~/.gemini/config/pstack-models.md`).

## Models (Smart Hybrid Policy)

Antigravity supports two complementary execution mechanisms:
1. **`invoke_subagent` (default):** Accepts four tier aliases: `Model: "inherit" | "pro" | "flash" | "flash_lite"`. Use `"inherit"` (or omit `Model`) by default; use `"pro"` / `"flash"` / `"flash_lite"` when configured or when scaling mechanical slices. Never silently downgrade verification or review roles.
2. **Built-in `swarm` (cross-vendor pinning):** Accepts exact model slugs returned by `swarm{action:"models", all:true}` (or `agy models`). Because `swarm` workers do not load `agents/poteto-agent.md`, every `swarm` worker brief must begin with:
   `Read <pstack>/skills/poteto-mode/worker.md, <pstack>/skills/poteto-mode/SKILL.md, and <pstack>/docs/harness/antigravity.md before any other work.`
   Always land worker changes before calling `swarm{action:"kill", name:"<worker>"}`.

| Cursor | Antigravity |
| --- | --- |
| `claude-<family>-<version>-<effort>[-fast]` (e.g., `claude-opus-5-5-xhigh-fast`, `claude-fable-5-2-high`) | For default delegates (`invoke_subagent`), use `Model: "inherit"` (or `"pro"` if configured). For cross-vendor panels via `swarm`, drop `-fast` and use the closest matching entitled slug from `swarm{action:"models", all:true}` (never pass `claude-fable-*` unless listed). |
| `grok-*`, `gpt-*`, `gemini-*` | For `arena` / `interrogate` panels, query `swarm{action:"models", all:true}` and pin distinct entitled vendor slugs via `swarm{action:"add", model:"<slug>"}`. If a family is unentitled or `swarm` is unavailable, fall back to `invoke_subagent` (`Model: "inherit"`) with distinct review lenses, and emit `Model fallback in Antigravity: <role> runs on <model>. <reason>.` (and note single-vendor limitation in `arena` reports; skip Phase C cross-judge if no distinct vendor is available). |
| `auto`, `inherit-parent` | `Model: "inherit"` on `invoke_subagent` (or omit `model` on `swarm`). |
| `pstack-models.mdc` (`~/.cursor/rules/pstack-models.mdc`) | Read user overrides from `~/.gemini/config/pstack-models.md` first (outside the plugin directory), falling back to `<pstack>/rules/pstack-models.md` (`trigger: model_decision`). Honor both `pstack-swarm workers` and legacy `swarm workers` lines identically. |

## setup-pstack

When running `/setup-pstack` in Antigravity:

- **Detect:** Call `swarm{action:"models", all:true}` (and optionally `agy models`) to enumerate entitled model slugs. Never invent a slug or append `-fast` unless that exact slug appears in the detected set. `inherit-parent` and `auto` are always valid.
- **Load & migrate state:** Read `~/.gemini/config/pstack-models.md` if it exists (outside `<pstack>`, so plugin updates never overwrite it). Migrate any `swarm workers:` line to `pstack-swarm workers:`; drop retired role names. If absent, start from `<pstack>/rules/pstack-models.md` defaults (or propose top detected coding/vendor slugs across entitled families for panel roles).
- **Budget & effort:** Apply `large` (xhigh), `medium` (high), or `small` (medium) along `xhigh` > `high` > `medium` > `low` using exact entitled slugs (no role above `xhigh`). Keep `inherit-parent` and `auto` unchanged.
- **Write:** Overwrite `~/.gemini/config/pstack-models.md` cleanly as plain markdown (no frontmatter needed; `<pstack>/rules/pstack-models.md` already has `trigger: model_decision` and points to it), preserving `# defaults: 3`, `# budget: ...`, and all role lines (using `pstack-swarm workers:`). Never write inside `<pstack>/` or project `AGENTS.md`/`GEMINI.md`.

## Paths

| Cursor | Antigravity |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | `.agents/skills/`, `~/.gemini/config/skills/` |
| `~/.cursor/plugins/`, `.cursor-plugin/plugin.json` | `.agents/plugins/`, `~/.gemini/config/plugins/pstack/`, `plugin.json` |
| `.cursor/rules/*.mdc`, always-applied rule | `.agents/rules/*.md`, `~/.gemini/config/rules/*.md` (use `trigger: always_on` or `model_decision`; Antigravity does not load `.mdc` files), or `AGENTS.md` / `GEMINI.md`. |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | Read the local copy `<pstack>/<path>` when it exists inside the plugin instead of fetching from GitHub. Give the user the GitHub URL only when sharing an external link. |
| `agent-transcripts`, `~/.cursor/projects/<slug>/agent-transcripts/` | App: `~/.gemini/antigravity/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`; CLI: `~/.gemini/antigravity-cli/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` (or `$ANTIGRAVITY_APP_DATA_DIR/brain/...`). Read `transcript_full.jsonl` when `transcript.jsonl` contains `truncated_fields`. Current conversation ID is `$ANTIGRAVITY_CONVERSATION_ID`. Use `$ANTIGRAVITY_PROJECT_ID` with Antigravity's built-in `conversations` skill (`ListConversations`) to avoid reading transcripts from unrelated projects. On native Windows, `worktree-audit.sh` requires Git Bash/WSL; otherwise run a targeted PowerShell + `git worktree list` check. |

## Cursor-only features

Antigravity has no Cursor Automations webhooks, Bugbot runner, Cursor cloud agents dashboard, or Cursor built-in PR tool. When a step requires one with no mapping below, output one line: `Skipped in Antigravity: <step>. <reason>.` and continue to the next step without stopping or retrying. Leave a named placeholder if a later step depends on its output.

| Cursor-only features | Antigravity |
| --- | --- |
| Cursor Automations (`cursor.sh/automations`, `cursor.com/automations`, `routines`, `update_state`, `SendToUser`, webhooks) | Skip with the `Skipped in Antigravity:` line (use Antigravity's `schedule` tool or built-in `automation` skill for Antigravity-native schedules). |
| Bugbot | Bugbot comments on a GitHub PR are ordinary review threads; triage them with `gh` CLI. Skip a step that starts, waits for, or configures Bugbot **only when the PR has no Bugbot check or comment**. |
| Cloud Agents (`environment: "cloud"` dashboard / remote VM) | Map `environment: "cloud"` to `Workspace: "share"` / `"branch"`; skip steps that require the Cursor cloud agent dashboard or remote VM itself. |
| `built-in PR tool` | Use `gh` CLI commands (e.g., `gh pr create`, `gh pr view`). Not a skip. |
| `cursor-team-kit` (`control-ui`, `deslop`, `control-cli`) & `make-bot-ui` | Map `control-ui` to Antigravity's `browser` subagent (`/browser` in CLI), `deslop` to `unslop` + `no-comments` (`comment-sicko`), and `control-cli` to `run_command` with stdout/stderr/exit-code proof. Skip `make-bot-ui` with the `Skipped in Antigravity:` line. |
