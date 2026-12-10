# pstack for Antigravity

An Antigravity-native adaptation of [Lauren Tan's `pstack`](https://github.com/cursor/plugins/tree/main/pstack) (`v0.15.51`, MIT) — rigorous engineering workflows, **60 skills** (including 24 core engineering principles and 22 `poteto-mode` playbooks), and **2 subagents** (`poteto-agent`, `comment-sicko`), adapted cleanly for Google Antigravity (`agy` CLI, App, and IDE).

## Install

### Option 1: Antigravity CLI (`agy`)

```bash
agy plugin install https://github.com/dapih/pstack-antigravity
```

Verify installation:

```bash
agy plugin list
```

### Option 2: Inside Antigravity (`/plugin`)

Run in Antigravity chat:

```text
/plugin install https://github.com/dapih/pstack-antigravity
```

### Option 3: Manual Clone / Copy-Paste

Clone or copy this repository folder directly into Antigravity's global or workspace plugins directory:

- **macOS / Linux (global):**
  ```bash
  git clone https://github.com/dapih/pstack-antigravity.git ~/.gemini/config/plugins/pstack
  ```
- **Windows PowerShell (global):**
  ```powershell
  git clone https://github.com/dapih/pstack-antigravity.git "$env:USERPROFILE\.gemini\config\plugins\pstack"
  ```
- **Per-workspace:** clone or copy into `.agents/plugins/pstack`.

Antigravity discovers the plugin automatically on your next turn.

## Quick Start

1. *(Optional)* Run `/setup-pstack` (or `/pstack:setup-pstack`) to detect your available Antigravity models, choose a reasoning budget, and save personal overrides to `~/.gemini/config/pstack-models.md`.
2. Start any non-trivial engineering task with `/poteto-mode` (or `/pstack:poteto-mode`).
3. New to pstack? Run `/poteto-help` or read the bundled [pstack guide](./docs/guide/README.md).

## Key Antigravity Adaptations

- **No `/swarm` collision (`pstack-swarm`):** Upstream `skills/swarm/` is renamed to `skills/pstack-swarm/` (`/pstack-swarm` / `/pstack:pstack-swarm`) so it never shadows Antigravity's built-in `/swarm` command or `swarm` tool.
- **Smart Hybrid multi-vendor execution:**
  - Routine delegates (`poteto-agent`, `comment-sicko`, `research`, `browser`) run via `invoke_subagent` with `inherit` / `pro` / `flash` / `flash_lite` tiers.
  - True multi-vendor panels (`/arena`, Phase C cross-vendor judge, `/interrogate`) use Antigravity's built-in `swarm` tool (`swarm{action:"models", all:true}` + `swarm{action:"add", model:"<slug>"}`) when multiple model families are entitled, with transparent fallback to `invoke_subagent` if single-vendor or unavailable.
- **Zero-bloat, update-safe model config:** [`rules/pstack-models.md`](./rules/pstack-models.md) uses `trigger: model_decision` (loaded only when a pstack skill is active), while user preferences live outside the plugin at `~/.gemini/config/pstack-models.md`.
- **Native Antigravity tool mappings:** Maps Cursor primitives (`Task`, `AskQuestion`, `todolist`, `control-ui`, `agent-transcripts`, `/loop`) to Antigravity primitives (`invoke_subagent`, `ask_question`, `update_steps`, `update_focus`, `run_workflow`, `browser` subagent, `schedule`, `/goal`, and `brain/` `transcript.jsonl`). See [`docs/harness/antigravity.md`](./docs/harness/antigravity.md) for the complete mapping reference.
- **Cursor-only features:** Cursor Automations webhooks, Bugbot runner, Cursor cloud dashboard, and `make-bot-ui` are skipped cleanly with a one-line notice; Bugbot PR comments and PR workflows use `gh` CLI.

## License & Attribution

- Upstream `pstack`: Copyright (c) 2026 Lauren Tan, MIT License ([`LICENSE`](./LICENSE)).
- Antigravity adaptation & packaging: [`NOTICE`](./NOTICE).
