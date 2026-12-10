---
trigger: model_decision
description: "Read ONLY when a pstack skill (/poteto-mode, /arena, /interrogate, /pstack-swarm, /architect, /setup-pstack, etc.) is active in this conversation. Defines pstack per-role models and Antigravity Smart Hybrid worker rules."
---

# pstack Model and Worker Rules (Antigravity)

**Scope.** This rule loads only when a pstack skill is active. Do not apply it to unrelated chats.

## Configuration Lookup Order

1. **User overrides (highest priority):** Read `~/.gemini/config/pstack-models.md` if it exists. `/setup-pstack` writes personal choices there—outside `~/.gemini/config/plugins/pstack/`—so plugin updates never overwrite your preferences.
2. **Plugin defaults (fallback):** For any role missing from `~/.gemini/config/pstack-models.md`, use the defaults below.

Never edit this plugin file directly to store personal preferences; run `/setup-pstack` or edit `~/.gemini/config/pstack-models.md`.

## Default Role Lines

```text
# pstack default model configuration (Antigravity Smart Hybrid baseline).
# Run /setup-pstack to detect entitled models (`swarm{action:"models", all:true}` / `agy models`)
# and write personalized overrides to ~/.gemini/config/pstack-models.md.
# defaults: 3
# budget: large (xhigh)
design and plan (architect, multi-phase-plan): inherit-parent
judgment and prose: inherit-parent
feature, refactoring: inherit-parent
bug-fix: inherit-parent
perf-issue: inherit-parent
hillclimb: inherit-parent
pstack-swarm workers: inherit-parent
arena runners: inherit-parent, inherit-parent
interrogate reviewers: inherit-parent, inherit-parent
arena cross-judge pool: auto
```

- **Zero-config baseline:** Every role defaults to `inherit-parent` / `auto` so pstack works immediately on any Antigravity account regardless of model entitlements.
- **Effort ceiling:** No role runs above `xhigh`.

## Smart Hybrid Worker Routing

- **Default delegates (`invoke_subagent`):** Use `invoke_subagent` for single-delegate and specialized work (`poteto-agent`, `comment-sicko`, `research`, `browser`, `image-generator`) and routine `pstack-swarm` slices running on `inherit`, `pro`, `flash`, or `flash_lite`.
- **Cross-vendor & model-pinned panels (`swarm`):** When a workflow requires explicit cross-vendor model diversity or pinned slugs—specifically `/arena` runners, `/arena` Phase C cross-vendor judge, `/interrogate` reviewers, or roles explicitly pinned to another vendor in `~/.gemini/config/pstack-models.md`—use Antigravity's built-in `swarm` tool:
  1. Discover entitled slugs via `swarm{action:"models", all:true}` (never invent a slug).
  2. Spawn each seat via `swarm{action:"add", name:"<seat>", model:"<slug>", workspace:"branch"|"share"|"inherit", brief:"Read <pstack>/skills/poteto-mode/worker.md, <pstack>/skills/poteto-mode/SKILL.md, and <pstack>/docs/harness/antigravity.md before any other work.\n..."}`.
  3. Land diffs before calling `swarm{action:"kill", name:"<seat>"}`.
- **Honest fallback:** If `swarm` is unavailable or only one vendor family is entitled, fall back to `invoke_subagent` (`Model: "inherit"`) and state one line: `Model fallback in Antigravity: <role> runs on <model>. <reason>.`
