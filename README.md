# pstack for Antigravity

A native **Google Antigravity** (`agy`) port of [Lauren Tan (`poteto`)'s `pstack`](https://github.com/cursor/plugins/tree/main/pstack) (`v0.15.51`, MIT) — rigorous engineering playbooks, **60 skills** (36 workflow skills + 24 engineering principles), **22 `poteto-mode` playbooks**, and **2 subagents** (`poteto-agent`, `comment-sicko`), automatically synced weekly with upstream and strictly validated with `agy plugin validate --strict`.

> *"If you want to go fast, go deep first. The goal is not to maximize LOC — in fact it's the opposite. pstack helps you write less, higher-quality, verifiable code, and parallelize with confidence."*

---

## How It Works (30-Second Overview)

1. **Start with `/poteto-mode`:** Pick `/poteto-mode` (or `/pstack:poteto-mode`) from the `/` menu and describe your task.
2. **Playbook routing:** `poteto-mode` classifies your task into one of **22 engineering playbooks** (bug fix, feature, refactor, performance, shipping, overnight run, etc.), opens a live checklist (`update_steps`), and pulls in the right skills and principles automatically.
3. **Delegation & verification:** It delegates work to `poteto-agent` (or cross-vendor `swarm` panels for `/arena` and `/interrogate`), enforces root-cause rigor and unslopped prose, and proves behavior against the real artifact before declaring done.

New to pstack? Run [`/poteto-help`](./skills/poteto-help/SKILL.md) to get guided to the right command, or walk through a full example in the bundled [pstack guide](./docs/guide/README.md).

---

## Install, Update & Uninstall

### Prerequisites

- **Google Antigravity** — Antigravity CLI (`agy`), Antigravity App, or Antigravity IDE
- **Optional** (only needed for specific workflows):
  - `gh` (GitHub CLI) — PR triage, `/babysit`, `/shipping`, and `/opening-a-pr`
  - `bun` — PR watcher scripts under `skills/poteto-mode/scripts/`
  - Node 22+ and Java 11+ (`tla2tools.jar`) — `/statechart` model checking

### Option 1: Antigravity CLI (`agy`)

```bash
agy plugin install https://github.com/dapih/pstack-antigravity
agy plugin list
```

To update later, re-run `agy plugin install https://github.com/dapih/pstack-antigravity`. To remove, run `agy plugin uninstall pstack`.

### Option 2: Inside Antigravity (`/plugin`)

In Antigravity chat:

```text
/plugin install https://github.com/dapih/pstack-antigravity
```

Use `/plugin` anytime to inspect, enable, disable, or uninstall it.

### Option 3: Manual Clone / Copy-Paste

Clone or copy this repository folder directly into Antigravity's global or workspace plugins folder:

- **macOS / Linux (global):**
  ```bash
  git clone https://github.com/dapih/pstack-antigravity.git ~/.gemini/config/plugins/pstack
  ```
- **Windows PowerShell (global):**
  ```powershell
  git clone https://github.com/dapih/pstack-antigravity.git "$env:USERPROFILE\.gemini\config\plugins\pstack"
  ```
- **Per-workspace:** clone or copy into `.agents/plugins/pstack`.

> **Windows + WSL note:** WSL (`~/.gemini/config/plugins/pstack`) and the Windows Antigravity App (`%USERPROFILE%\.gemini\config\plugins\pstack`) keep separate global plugin directories. Install in both if you use both.

Start a **new conversation** after installing so Antigravity discovers all skills and subagents.

---

## Quick Start & Cheat Sheet

Two steps to get going:

1. *(Optional)* Run [`/setup-pstack`](./skills/setup-pstack/SKILL.md) to detect your entitled Antigravity models, pick a reasoning budget, and save personal overrides to `~/.gemini/config/pstack-models.md` (stored outside the plugin directory so updates keep your choices). Out of the box, every role works zero-config on your active session model (`inherit-parent` / `auto`).
2. Run [`/poteto-mode`](./skills/poteto-mode/SKILL.md) at the start of any non-trivial task.

*(Note: Depending on your Antigravity surface, plugin skills appear as `/<skill>` or `/pstack:<skill>` in the `/` menu.)*

### What should I run?

| Goal | Run |
| --- | --- |
| Implement a feature, fix a bug, refactor, or ship a PR | `/poteto-mode <your task>` |
| Not sure which skill or playbook fits | `/poteto-help <what you're trying to do>` |
| Understand how or why a subsystem was built | `/how <question>`, `/why <question>`, or `/teach <topic>` |
| Challenge a diff with adversarial multi-model review | `/interrogate review this diff` |
| Compare N parallel approaches and merge the best parts | `/arena <prompt>` |
| Fan out independent slices across parallel workers | `/pstack-swarm <slices & goal>` |
| Clean up AI prose tells or unnecessary comments | `/unslop`, `/no-comments`, or `/bro` |

### Example Prompts

```text
/poteto-mode this PR has a subtle bug where scroll drifts every 750ms even when idle. repro first, then fix and verify.
```

```text
/poteto-mode build a small feature behind a feature flag. verify it really works.
```

```text
/goal /poteto-mode i'm going to bed. land the stack even if ci flakes. i want everything merged by morning.
```

```text
/how do we cancel runs? do we have an n+1 when we look up every run to cancel?
```

<details>
<summary>All 20+ prompt examples (click to expand)</summary>

```text
bug fix:           /poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even
                   when idle. repro first, then fix and verify.
perf:              /poteto-mode a big list takes a second or two to load even though we virtualize.
                   run a cpu trace and tell me why.
feature:           /poteto-mode build a small feature behind a feature flag. verify it really works.
prototype:         /poteto-mode build two prototypes of the markdown renderer so we can compare.
                   spawn an agent for each.
multi-phase:       /poteto-mode open source these skills as a plugin. nothing internal leaks, work
                   in a temp dir, show me the dependency graph first.
overnight run:     /goal /poteto-mode i'm going to bed. land the stack even if ci flakes. i want
                   everything merged by morning.
babysit:           /poteto-mode check on pr 123. anything outstanding?
visual parity:     /poteto-mode the row spacing is too tall when this flag is on. the second image
                   is correct. repro and fix until it matches.
figure it out:     /poteto-mode i'm stepping away. migrate every caller from the synchronous store
                   to the new async one, keeping behavior identical. i want to trust it was done
                   right when i'm back.
how:               /how do we cancel runs? do we have an n+1 when we look up every run to cancel?
why:               /why is this feature flag not on yet?
architect:         design this instrumentation to be high signal with no false positives. /architect
                   this first.
arena:             /arena take my prompt to the arena verbatim. i want to compare their proposals
                   with yours.
pstack-swarm:      /pstack-swarm check every package under packages/ against its check.sh. one worker
                   per package. one report.
interrogate:       /interrogate review this pr.
tdd:               /tdd implement
unslop:            can we unslop and tighten the new changes?
reflect:           /reflect that took too long. capture what we learned so the next run doesn't
                   repeat it.
correct:           /correct
no-prose:          /no-prose
show-me-your-work: /show-me-your-work keep a decision trail i can review when i'm back.
automate-me:       /automate-me
help:              /poteto-help which skill should i use to review this branch?
```

</details>

---

## What's Inside

Most skills carry `disable-model-invocation: true`, so they stay out of your context window until you invoke them (or `poteto-mode` routes to them).

<details>
<summary>All 22 poteto-mode playbooks</summary>

| Playbook | When `poteto-mode` picks it |
| --- | --- |
| [investigation](./skills/poteto-mode/playbooks/investigation.md) | Read-only subsystem or root-cause questions. |
| [bug fix](./skills/poteto-mode/playbooks/bug-fix.md) | Reproduce a defect, root-cause it, and fix with runtime evidence. |
| [perf](./skills/poteto-mode/playbooks/perf-issue.md) | Trace a measured slowness and improve it against a baseline. |
| [hillclimb](./skills/poteto-mode/playbooks/hillclimb.md) | Sustained scientific loop improving one metric against a target with a frozen harness and one commit per win. |
| [runtime forensics](./skills/poteto-mode/playbooks/runtime-forensics.md) | Diagnose a live symptom (leak, idle CPU spin, glitch) from instrumentation. |
| [trace forensics](./skills/poteto-mode/playbooks/trace-forensics.md) | Diagnose a captured profiling artifact (`cpuprofile`, trace, spindump, heap snapshot). |
| [feature](./skills/poteto-mode/playbooks/feature.md) | New or changed behavior built from a named data shape. |
| [refactoring](./skills/poteto-mode/playbooks/refactoring.md) | Behavior-preserving structural change pinned by tests or equivalence checks. |
| [prototype](./skills/poteto-mode/playbooks/prototype.md) | Throwaway sketch to settle a design or empirical fork by observing it. |
| [visual parity](./skills/poteto-mode/playbooks/visual-parity.md) | Pixel-exact UI equivalence between two implementations. |
| [authoring a skill](./skills/poteto-mode/playbooks/authoring-a-skill.md) | Writing or editing a `SKILL.md`. |
| [eval](./skills/poteto-mode/playbooks/eval.md) | Blinded evaluation of a skill or prompt change verified from transcripts. |
| [babysit](./skills/poteto-mode/playbooks/babysit.md) | Drive a PR or stack to merge-ready: conflicts, review threads, CI. |
| [shipping](./skills/poteto-mode/playbooks/shipping.md) | Independently verify a green stack, then land bottom-up via `gh`. |
| [autonomous run](./skills/poteto-mode/playbooks/autonomous-run.md) | Drive a long task to completion without stopping (pairs with Antigravity `/goal`). |
| [autopilot-full](./skills/poteto-mode/playbooks/autopilot-full.md) | Run independent PRs to merged with one owner per PR and independent verification per head. |
| [autopilot-stack](./skills/poteto-mode/playbooks/autopilot-stack.md) | `autopilot-full` without merging — build and verify PRs ready for review. |
| [session pickup](./skills/poteto-mode/playbooks/session-pickup.md) | Resume or take over a prior agent's in-flight work. |
| [pause safely](./skills/poteto-mode/playbooks/pause-safely.md) | Suspend in-flight work cleanly so it can be resumed later. |
| [multi-phase plan](./skills/poteto-mode/playbooks/multi-phase-plan.md) | Work spanning multiple phases or stacked PRs. |
| [worktree cleanup](./skills/poteto-mode/playbooks/worktree-cleanup.md) | Safety-gated disk reclamation for merged or stale git worktrees and simulators. |
| [opening a pr](./skills/poteto-mode/playbooks/opening-a-pr.md) | Small ordered commits, `/unslop` + `/no-comments`, conventional title, briefing body via `gh pr create`. |

</details>

<details>
<summary>All 36 workflow skills</summary>

Many skills (`unslop`, `bro`, `how`, `why`, `tdd`, `typescript-best-practices`, `arena`, `pstack-swarm`, `interrogate`, `reflect`, `show-me-your-work`, `figure-it-out`, `automate-me`, `correct`, `benchmark-checklist`, `in-your-own-words`, `sharpen`, `reframe`, `statechart`) also work standalone outside `/poteto-mode`.

| Skill | Use it when |
| --- | --- |
| [`/poteto-mode`](./skills/poteto-mode/SKILL.md) | Default entry point for any non-trivial engineering task. |
| [`/poteto-help`](./skills/poteto-help/SKILL.md) | You're new to pstack or unsure which skill, playbook, or principle fits. |
| [`/in-your-own-words`](./skills/in-your-own-words/SKILL.md) | You want the agent to play back your goal and problem before starting. |
| [`/sharpen`](./skills/sharpen/SKILL.md) | You want a prompt made deeper (not bigger) before sending it. |
| [`/reframe`](./skills/reframe/SKILL.md) | You can't clearly name what you're building yet and want expert reframing from your files. |
| [`/how`](./skills/how/SKILL.md) | You want a walkthrough of how a subsystem works. |
| [`/why`](./skills/why/SKILL.md) | You want the historical motivation from commits and PR discussions. |
| [`/teach`](./skills/teach/SKILL.md) | You want a plain, diagram-by-diagram explanation combining `/how` + `/why`. |
| [`/recall`](./skills/recall/SKILL.md) | You want recent context rebuilt from transcripts, git, and records. |
| [`/ketchup`](./skills/ketchup/SKILL.md) | You want what changed since your last message plus every decision waiting on you. |
| [`/ketchup-video`](./skills/ketchup-video/SKILL.md) | You want `/ketchup` rendered as a short subtitled slide video. |
| [`/blast-radius`](./skills/blast-radius/SKILL.md) | You want to find what a small change could break and prove safety with a run. |
| [`/architect`](./skills/architect/SKILL.md) | You want caller usage, types, and module boundaries settled before writing code. |
| [`/arena`](./skills/arena/SKILL.md) | You want N parallel competing attempts, cross-judged and grafted into one base. |
| [`/pstack-swarm`](./skills/pstack-swarm/SKILL.md) | You want N parallel workers across different slices or races, then one aggregated report. |
| [`/interrogate`](./skills/interrogate/SKILL.md) | You want multiple models to adversarially try to break your diff, keeping only proven findings. |
| [`/tdd`](./skills/tdd/SKILL.md) | You're fixing a bug with a cheap local test path — failing test first, then minimal fix. |
| [`/benchmark-checklist`](./skills/benchmark-checklist/SKILL.md) | You want to scientifically vet a measured speedup or regression before trusting it. |
| [`/no-comments`](./skills/no-comments/SKILL.md) | Strip unnecessary comments via `comment-sicko` and flag `MUST KILL` refactor targets. |
| [`/typescript-best-practices`](./skills/typescript-best-practices/SKILL.md) | Concrete TypeScript type-system discipline rules. |
| [`/figure-it-out`](./skills/figure-it-out/SKILL.md) | Design a custom auditable playbook when no bundled playbook fits. |
| [`/show-me-your-work`](./skills/show-me-your-work/SKILL.md) | Maintain and audit a reviewable TSV decision trail. |
| [`/create-verification-skill`](./skills/create-verification-skill/SKILL.md) | Generate a project-local `verify-*` skill with a feature map to prove real app behavior. |
| [`/maintain-verification-skill`](./skills/maintain-verification-skill/SKILL.md) | Keep a project's verification skill and feature map synced with the app. |
| [`/create-formal-verification-skill`](./skills/create-formal-verification-skill/SKILL.md) | Formally verify races, retries, state machines, or invariants (TLA+, Lean, etc.). |
| [`/maintain-formal-verification-skill`](./skills/maintain-formal-verification-skill/SKILL.md) | Re-sync a formal verification skill after code changes. |
| [`/statechart`](./skills/statechart/SKILL.md) | Check a TLA+ model or Lean 4 proof and render a Mermaid statechart with counterexample paths. |
| [`/unslop`](./skills/unslop/SKILL.md) | Remove AI writing tells from prose. |
| [`/bro`](./skills/bro/SKILL.md) | Restate the last message in plain human language, no jargon. |
| [`/technical-writing`](./skills/technical-writing/SKILL.md) | Layered doc standard (Diátaxis + Google developer style + STE + Global English). |
| [`/no-prose`](./skills/no-prose/SKILL.md) | Cut agent-facing markdown bloat and replace enforceable prose with code, types, lints, or tests. |
| [`/automate-me`](./skills/automate-me/SKILL.md) | Mine your transcripts to draft a personalized `<name>-mode` skill. |
| [`/reflect`](./skills/reflect/SKILL.md) | Capture lessons from a long task as durable skill edits. |
| [`/correct`](./skills/correct/SKILL.md) | Eliminate recurring mistake classes via architecture, types, lints, and tests. |
| [`/setup-pstack`](./skills/setup-pstack/SKILL.md) | Configure per-role models and reasoning budget (`~/.gemini/config/pstack-models.md`). |
| [`/make-bot-ui`](./skills/make-bot-ui/SKILL.md) | Cursor Automations webhook dashboard (skipped in Antigravity). |

</details>

<details>
<summary>All 24 engineering principles</summary>

`poteto-mode` indexes all 24 principles at task start and navigates to each leaf skill whenever a rule applies:

| Principle | Group | Rule |
| --- | --- | --- |
| [laziness-protocol](./skills/principle-laziness-protocol/SKILL.md) | core | Bias toward deletion and the smallest change that solves the problem. |
| [foundational-thinking](./skills/principle-foundational-thinking/SKILL.md) | core | Get core types, data structures, and boundaries right before writing logic. |
| [redesign-from-first-principles](./skills/principle-redesign-from-first-principles/SKILL.md) | core | Redesign as if the requirement had been foundational from day one. |
| [attack-the-premise](./skills/principle-attack-the-premise/SKILL.md) | core | After two failed fixes sharing one premise, write down and test the premise directly. |
| [subtract-before-you-add](./skills/principle-subtract-before-you-add/SKILL.md) | core | Delete dead weight first, then build on the simpler base. |
| [minimize-reader-load](./skills/principle-minimize-reader-load/SKILL.md) | core | Collapse one-caller wrappers and shrink mutable scope. |
| [outcome-oriented-execution](./skills/principle-outcome-oriented-execution/SKILL.md) | core | Converge on the target architecture instead of preserving throwaway compatibility layers. |
| [experience-first](./skills/principle-experience-first/SKILL.md) | core | Choose user delight over implementation convenience. |
| [exhaust-the-design-space](./skills/principle-exhaust-the-design-space/SKILL.md) | core | Compare 2–3 competing prototypes side by side before committing. |
| [build-the-lever](./skills/principle-build-the-lever/SKILL.md) | core | Build the script, codemod, or check that does or proves the work instead of doing it by hand. |
| [model-the-domain](./skills/principle-model-the-domain/SKILL.md) | architecture | Encode the domain in a structure instead of scattered conditionals. |
| [boundary-discipline](./skills/principle-boundary-discipline/SKILL.md) | architecture | Concentrate guards at system boundaries; keep internal logic pure. |
| [type-system-discipline](./skills/principle-type-system-discipline/SKILL.md) | architecture | Make illegal states unrepresentable, brand semantic primitives, parse at boundaries. |
| [make-operations-idempotent](./skills/principle-make-operations-idempotent/SKILL.md) | architecture | Converge to the same end state regardless of partial prior runs. |
| [migrate-callers-then-delete-legacy-apis](./skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | architecture | Migrate callers and delete the old API in the same wave. |
| [separate-before-serializing-shared-state](./skills/principle-separate-before-serializing-shared-state/SKILL.md) | architecture | Eliminate sharing first; serialize structurally only for real invariants. |
| [prove-it-works](./skills/principle-prove-it-works/SKILL.md) | verification | Verify against the real artifact, never a proxy or "it compiles". |
| [fix-root-causes](./skills/principle-fix-root-causes/SKILL.md) | verification | Trace each symptom back to the first place the system went wrong and fix it there. |
| [sequence-verifiable-units](./skills/principle-sequence-verifiable-units/SKILL.md) | verification | Break work into small verifiable units and verify each before the next. |
| [test-behavior-not-implementation](./skills/principle-test-behavior-not-implementation/SKILL.md) | verification | Assert observable user behavior, not internals. |
| [explain-the-number](./skills/principle-explain-the-number/SKILL.md) | verification | Identify the limiter and rule out measurement artifacts before trusting any number. |
| [guard-the-context-window](./skills/principle-guard-the-context-window/SKILL.md) | delegation | Route bulk reads to subagents; keep summaries in the main thread. |
| [never-block-on-the-human](./skills/principle-never-block-on-the-human/SKILL.md) | delegation | Proceed on reversible work; reserve confirmation for irreversible actions. |
| [encode-lessons-in-structure](./skills/principle-encode-lessons-in-structure/SKILL.md) | meta | Encode recurring rules as types, lints, or scripts instead of more prose. |

</details>

### Bundled Subagents

- **[`poteto-agent`](./agents/poteto-agent.md)** — delegate subagent (`model: inherit`, `inheritMcp: true`) spawned during `/poteto-mode` runs. `/poteto-mode` itself stays in the main chat that owns the playbook and checklist; `poteto-agent` reads `poteto-mode/SKILL.md` and `docs/harness/antigravity.md` before doing work.
- **[`comment-sicko`](./agents/comment-sicko.md)** — comment auditor invoked via `/no-comments` to delete unnecessary comments and flag `MUST KILL` refactor targets without modifying application logic.

---

## How It Adapts to Antigravity

pstack skills keep upstream Cursor terminology so updates stay traceable and easy to sync weekly. **23 skills** automatically point to [`docs/harness/antigravity.md`](./docs/harness/antigravity.md), which maps Cursor primitives to Antigravity at runtime:

| Upstream Cursor Concept | Antigravity Equivalent |
| --- | --- |
| `Task` (delegates) | `invoke_subagent` (`poteto-agent`, `comment-sicko`, `research`, `browser`), or `run_workflow` for large code-driven fan-out |
| Cross-vendor panels (`/arena`, `/interrogate`) | Built-in `swarm` (`swarm{action:"models", all:true}` + `swarm{action:"add", model:"<slug>"}`), with fallback to `invoke_subagent` |
| `/swarm` skill | Renamed to `/pstack-swarm` (`skills/pstack-swarm/`) so Antigravity's native `/swarm` stays untouched |
| `AskQuestion` & todolist | `ask_question`, `update_steps`, and `update_focus` |
| `/loop` & overnight runs | `/goal`, `schedule` tool (`DurationSeconds` / `CronExpression`), and built-in `automation` skill |
| `control-ui`, `deslop`, `control-cli` | `browser` subagent, `/unslop` + `/no-comments`, and `run_command` with captured stdout/stderr/exit code |
| `create-skill` & planning | Antigravity built-in `agy-customizations` skill, `/plan`, and `/grill-me` |
| `agent-transcripts` | App/CLI/IDE `brain/<id>/.system_generated/logs/transcript.jsonl` + built-in `conversations` skill |
| `pstack-models.mdc` | Conditional [`rules/pstack-models.md`](./rules/pstack-models.md) (`trigger: model_decision`) + user overrides in `~/.gemini/config/pstack-models.md` |

### Smart Hybrid Model Policy & Zero-Bloat Config

- **Zero context cost when idle:** [`rules/pstack-models.md`](./rules/pstack-models.md) uses `trigger: model_decision`, so Antigravity loads it only when a pstack skill is active.
- **Update-safe preferences:** `/setup-pstack` writes personal overrides to `~/.gemini/config/pstack-models.md` outside the plugin folder, so updating or reinstalling `pstack` never overwrites your settings.
- **True cross-vendor diversity where it counts:** Routine delegates run cleanly via `invoke_subagent` (`inherit` / `pro` / `flash` / `flash_lite`). When a skill needs explicit cross-vendor model diversity (`/arena` runners, Phase C cross-vendor judging, or `/interrogate` panels), it uses Antigravity's built-in `swarm` model pinning when multiple model families are entitled — and falls back honestly to `invoke_subagent` otherwise.

### Omitted or Skipped Cursor-Only Features

- Cursor Automations webhooks (`automations/benny/`, `make-bot-ui`), triggering Bugbot, and Cursor's remote cloud dashboard are omitted or skipped with a one-line `Skipped in Antigravity:` note (existing Bugbot comments on GitHub PRs are triaged normally via `gh`).

---

## Make It Yours

- **Keep `/poteto-mode` tailored:** Run [`/automate-me`](./skills/automate-me/SKILL.md) to mine your recent transcripts and draft a `<your-name>-mode` routing skill on top of pstack, or run [`/reflect`](./skills/reflect/SKILL.md) and [`/correct`](./skills/correct/SKILL.md) to turn lessons into durable rules and checks.
- **Pair with Antigravity's built-ins:** Use `/plan` and `/grill-me` for upfront design alignment, `/compact` to manage context, and `/goal` for long-running autonomous execution.

---

## License & Attribution

- **Upstream `pstack`:** Copyright (c) 2026 Lauren Tan (`poteto`), MIT License ([`LICENSE`](./LICENSE)).
- **Antigravity adaptation & weekly sync:** Maintained for Antigravity ([`NOTICE`](./NOTICE)).
