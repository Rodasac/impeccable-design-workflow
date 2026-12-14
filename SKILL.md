---
name: impeccable-design-workflow
description: Apply Impeccable design craft to web, app, and native frontends. Route a design request to the right playbook (shape, init, critique, audit, polish, and refinement commands), build or redesign the surface to a production craft floor, then verify the rendered result and report a heuristic critique score. Uses the Impeccable engine when it is installed in the project and degrades to the bundled command catalog and craft rubric when it is not.
version: 0.1.0
license: Apache-2.0
od:
  mode: prototype
  surface: web
  scenario: design
---

# Impeccable Design Workflow

Bring the [Impeccable](https://github.com/pbakaus/impeccable) design-craft workflow into OpenDesign. This skill turns a design request into a guided run: discover only what is material, load the right playbook, build or refine the surface to a production craft floor, then look at the rendered result and critique it before calling the work done.

Use this skill for landing pages, marketing sites, dashboards, web apps, components, design systems (`DESIGN.md`), and native iOS/Android screens — whether you are creating something new, redesigning it, or refining what already exists.

## Principles

- **Finish the job.** No hedging, no shortcuts. The deliverable is complete, except assets only the user can provide.
- **The brief wins.** Honor pinned aesthetics, eras, materials, fonts, palettes, copy, and constraints even when they conflict with your taste or a default rule. Redirecting a clear brief toward your preferences is failure.
- **Refinement preserves; redesign replaces.** Refinement keeps the incumbent identity, behavior, copy, and everything outside scope; ask before replacing factual copy or adding claims. Redesign keeps product truth, content, function, native affordances, and constraints, but treats the old look as anti-reference and chooses a replacement world in new-work — never settle for polish on a discarded look. A missing `DESIGN.md` alone does not make a project greenfield.
- **Scale ambition to the surface mode.** Persuade and Experience get full commitment: bold, distinct work with a point of view. On Operate and Read, ambition shows as precision and restraint, and patterns the visitor already knows earn their place.
- **Verify by looking.** Check the rendered result at the sizes it ships at, batch the fixes one look reveals, then look again. Code review alone is not verification.
- **Tokens come from the project.** Follow the active `DESIGN.md` / design-system tokens; do not invent a parallel token set or override brand tokens with defaults.

## Setup

### 1. Detect the Impeccable toolkit

Look for an installed Impeccable skill folder in the project first (in this order):

1. `.claude/skills/impeccable/`
2. `.agents/skills/impeccable/`
3. `.agent/skills/impeccable/`
4. `~/.claude/skills/impeccable/`

The toolkit is complete when the folder has `SKILL.md` (or `reference/` playbooks), `reference/`, and the launcher `scripts/impeccable` (`scripts/impeccable.cmd` on Windows without `sh`).

- If it is **missing** and the user has approved installing project dependencies, run `npx impeccable install` from the project root (needs network access; upstream: <https://github.com/pbakaus/impeccable>). Do not block the run on this: if install is unavailable, skipped, or fails, switch to **Degraded mode** below and say so in one line.
- Never vendor or rewrite the upstream reference files into this plugin; always prefer the installed toolkit so its playbooks and engine stay current.

### 2. Load project context

When the launcher is available, run it **once per session** from the project root (keep the working directory at the user's project; pass `--target <path>` for a named source file or route):

```sh
.claude/skills/impeccable/scripts/impeccable context
```

Follow the directives it prints, read any map sections it calls for, and do not rerun it in the same session. If the launcher refuses or fails, do not retry: say once that context loading did not run and you will read the project context directly, then read existing `PRODUCT.md` and `DESIGN.md` yourself and continue.

### 3. Pick the surface mode

Infer the mode from the surface being designed, not from the product, and record it in the surface brief:

| Mode | Visitor intent | Typical surfaces |
| --- | --- | --- |
| **Persuade** | Decides and acts | Landing pages, marketing, pricing |
| **Operate** | Completes a task | Apps, dashboards, tools |
| **Read** | Understands something | Docs, articles, docs indexes |
| **Experience** | Is inside the work | Portfolios, galleries, showcases |

When the request pins a mode, that mode wins.

## Workflow

### Stage 1 — Discovery (ask only what is material)

Collect what you already have before asking: the request, attached files, the project tree, `PRODUCT.md`, `DESIGN.md`, and the plugin inputs (`target`, `command`, `mode`, `constraints`).

Ask the user only when an unresolved answer would materially change the direction, structure, or delivery — one short prose line plus the question form for the OpenDesign discovery stage. A first turn, a new project, or an unfilled optional field is not a reason to ask; treat missing optional values as unresolved facts, infer reasonable defaults, and state the assumptions in your final report.

Confirm or infer:

- **Target** — the file, route, screen, or existing surface.
- **Command** — explicit or implied Impeccable command; when `auto`, choose from the routing table below. If two commands fit equally, ask once.
- **Mode** — Persuade / Operate / Read / Experience.
- **Type of work** — new surface, refinement, or redesign.
- **Pinned direction** — anything the user fixed (brand, palette, type, copy, references, deadline).

### Stage 2 — Plan (route to the playbook)

Use `assets/impeccable-commands.md` (bundled with this plugin) as the routing table. With the full toolkit installed, load the matching playbook from the toolkit's `reference/` folder before editing anything.

Default routes:

- **New surface, replacement world, or build from an approved comp** → toolkit `reference/new-work.md` (with `new-work-world.md` for a new/replacement world, `new-work-comp.md` for an approved comp). If `PRODUCT.md` is missing, run `init` first, then resume `new-work` without rerunning `context`.
- **Plan UX/UI before writing code** → `shape`.
- **Inspect or review only** → `critique` (heuristic score) and/or `audit` (accessibility, performance, responsive).
- **Refine an existing surface** → the matching refinement command (`bolder`, `quieter`, `distill`, `harden`, `onboard`, `animate`, `colorize`, `typeset`, `layout`, `delight`, `overdrive`, `clarify`, `adapt`, `optimize`).
- **Document or extract a system** → `document`, `extract`.
- **No command given and the user asked for the menu** → present the routing menu; never auto-run a command the user did not ask for.

Read the craft floor immediately before any UI edit, including small refinements:

- Toolkit installed: read `reference/craft-floor.md`.
- Degraded mode: read the **Craft floor** section of `assets/impeccable-commands.md`.

Write a short todo plan (`todo-write` atom) covering: context loaded, playbook chosen, build/refine steps, verification shots, critique pass, polish pass.

### Stage 3 — Build or refine

Implement the change in the project:

- For a new surface or redesign, choose a clear visual world in `new-work` and commit to it. Do not average two directions into a bland compromise.
- For a refinement, touch only what the brief and command scope allow. Preserve incumbent identity, behavior, and copy; ask before changing factual copy or adding claims.
- Ship production-grade code: real content and states (loading, empty, error, long text), real imagery when the brief calls for it, responsive behavior at the sizes the surface ships at, keyboard and focus behavior, and reduced-motion handling where motion is added.
- Keep the active design system as the source of truth: use its tokens, components, and conventions; update `DESIGN.md` only when the change intentionally changes the system (for example a redesign's replacement world).
- Keep the work runnable in OpenDesign: the project files must build/preview without relying on the Impeccable toolkit at runtime.

For deeper Operate/Read guidance the toolkit provides `reference/mode-operate.md`, `mode-persuade.md`, and `mode-read.md`; load them when the surface warrants it. On `ios`, `android`, or `adaptive` targets use the toolkit's native playbooks (`*.native.md`, `ios.md`, `android.md`) when present.

### Stage 4 — Critique and verify (loop until the work holds up)

Do not skip this stage because the code "looks right."

1. **Look at the rendered result** at shipped sizes. With the toolkit installed, use the launcher screenshots (`scripts/impeccable shot <page>`, with `--target <path>` for a named file or route) and inspect what they show. Degraded mode: render with the project's own dev/preview server and inspect the result if the environment supports it; otherwise state clearly that visual verification could not run.
2. **Run the critique playbook** (`critique`) and score the result on the toolkit's heuristic rubric. Degraded mode: use the five-dimension rubric in `assets/impeccable-commands.md`.
3. **Run the audit playbook** (`audit`) for accessibility, performance, and responsive checks on anything user-facing.
4. **Batch the fixes** one look reveals, apply them, then look again. Repeat until the critique score is at least 4/5 on every dimension or three iterations have run.
5. Record: score before and after, what changed each iteration, and every check that could not run.

Inside OpenDesign runs, this stage maps to the `critique-theater` atom; emit its structured score rather than a vague "looks good."

### Stage 5 — Polish and report

- Run a final pass for the surface's mode: `polish` for shipping quality, and any refinement command the brief still calls for.
- Re-verify after the last edit; do not leave unverified changes.
- Report back concisely:
  - Files created or changed.
  - Commands and playbooks used (or degraded-mode fallback).
  - Critique score before → after, per dimension.
  - Verification performed (screenshots/sizes/breakpoints) and anything that could not be verified.
  - Remaining known issues, upgrades, and assumptions.

## Engine utilities and guardrails

When the Impeccable toolkit is installed, its launcher provides more than design playbooks:

- `scripts/impeccable context [--target <path>]` — once-per-session project context.
- `scripts/impeccable shot <page>` — rendered screenshots used for verification.
- `scripts/impeccable pin <pin|unpin> <command>` — standalone shortcut management.
- `reference/hooks.md` and `reference/doctor.md` — hook and artifact-health questions.

Guardrails:

- Never repair `CONTEXT_STALE` drift as a side effect of design work; items marked `auto` fix on write, and anything else is a separate, explicit task.
- If the launcher fails on its first use, fall back to reading `PRODUCT.md` / `DESIGN.md` directly as described in Setup; do not retry it in a loop.
- Never claim a score, screenshot, or check you did not actually produce. Degraded-mode outputs must be labeled as such.

## Degraded mode (toolkit not installed)

The workflow still works without the Rust engine or reference folder:

1. Read `assets/impeccable-commands.md` for the command routing table, the craft floor, and the five-dimension rubric.
2. Read `PRODUCT.md` and `DESIGN.md` directly when present; capture missing purpose/audience/constraints from the user instead of inventing them.
3. Follow Stages 1–5 with the bundled definitions in place of toolkit playbooks.
4. State in the final report that the run used the bundled fallback, and offer to install the full toolkit (`npx impeccable install`) for the complete playbook set, engine context, and screenshot verification.
