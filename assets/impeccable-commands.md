# Impeccable Command Catalog and Craft Floor

Bundled reference for the **impeccable-design-workflow** plugin. It summarizes the command routing and craft baseline from [Impeccable](https://github.com/pbakaus/impeccable) (Apache-2.0) so the workflow can run when the full toolkit is not installed. When the toolkit **is** installed (`.claude/skills/impeccable/`), its own `reference/*.md` playbooks and `scripts/impeccable` launcher are authoritative and replace this file wherever they differ.

## Command routing

Choose the command from the user's request. If two commands fit equally, ask once. If the user asked for the menu, present the routing list and let them pick; never auto-run a command they did not request.

| Command | When to use | Toolkit playbook |
| --- | --- | --- |
| `shape` | Plan UX and UI before writing code, then enter new-work | `reference/shape.md` |
| `init` | Capture `PRODUCT.md` (purpose, audience, constraints); alias: `teach` | `reference/init.md` |
| `new-work` | New surface, replacement visual world, or build from an approved comp | `reference/new-work.md` (+ `new-work-world.md`, `new-work-comp.md`) |
| `craft` | Deprecated alias for `new-work` | `reference/craft.md` |
| `document` | Generate `DESIGN.md` from existing code | `reference/document.md` |
| `extract` | Extract reusable tokens and components | `reference/extract.md` |
| `critique` | UX design review with a heuristic score | `reference/critique.md`, `reference/critique-rubric.md` |
| `audit` | Accessibility, performance, and responsive checks | `reference/audit.md` (+ `audit.native.md`) |
| `polish` | Final quality pass before shipping | `reference/polish.md` |
| `bolder` | Amplify safe or bland designs | `reference/bolder.md` |
| `quieter` | Tone down aggressive or loud designs | `reference/quieter.md` |
| `distill` | Strip to essence and remove complexity | `reference/distill.md` |
| `harden` | Production errors, i18n, and edge cases | `reference/harden.md` |
| `onboard` | First-run flows and empty states | `reference/onboard.md` |
| `animate` | Add purposeful motion | `reference/animate.md` |
| `colorize` | Add strategic color | `reference/colorize.md` |
| `typeset` | Improve typography and fonts | `reference/typeset.md` |
| `layout` | Fix spacing, rhythm, and hierarchy | `reference/layout.md` |
| `delight` | Add personality and memorable touches | `reference/delight.md` |
| `overdrive` | Push past conventional limits | `reference/overdrive.md` |
| `clarify` | Improve UX copy, labels, and error messages | `reference/clarify.md` |
| `adapt` | Adapt for devices and screen sizes | `reference/adapt.md` (+ `adapt.native.md`) |
| `optimize` | Diagnose and fix UI performance | `reference/optimize.md` |
| `live` | Visual mode: pick elements in the browser | `reference/live.md`, `reference/live-setup.md` |
| `generate` | Variants of a named element to choose from in the live browser | `reference/generate.md` |

Supporting playbooks: `reference/mode-operate.md`, `reference/mode-persuade.md`, `reference/mode-read.md`, `reference/operate.md`, `reference/ios.md`, `reference/android.md`, `reference/region-map.md`, `reference/hooks.md`, `reference/doctor.md`, `reference/routing.md`, and the degraded fallbacks under `reference/degraded/`.

## Surface modes

- **Persuade** — the visitor decides and acts: landing pages, marketing, pricing. Ship real imagery when the brief needs it; full commitment, a clear point of view.
- **Operate** — the visitor completes a task: apps, dashboards, tools. Scanability, consistency, and the real usage scene lead; ambition shows as precision and restraint.
- **Read** — the visitor understands something: docs, articles, docs indexes. Structure for comprehension first.
- **Experience** — the visitor is inside the work: portfolios, galleries, showcases. The artifact leads and chrome recedes.

## Engine launcher cheatsheet

When the toolkit is installed, run these from the project root (fallback path shown; prefer the base directory the runtime reports):

```sh
.claude/skills/impeccable/scripts/impeccable context [--target <path>]   # once per session
.claude/skills/impeccable/scripts/impeccable shot <page>                # rendered verification
.claude/skills/impeccable/scripts/impeccable pin <pin|unpin> <command>  # shortcut management
```

On Windows without `sh`, use `.claude/skills/impeccable/scripts/impeccable.cmd`. If the launcher refuses or fails once, do not retry; read `PRODUCT.md` and `DESIGN.md` directly and continue.

## Craft floor (degraded mode)

Read this immediately before any UI edit. The installed toolkit's `reference/craft-floor.md` is the fuller, authoritative version.

1. **Start from real truth.** Use the project's content, brand, and constraints from the brief, `PRODUCT.md`, `DESIGN.md`, and existing code. Do not invent claims, metrics, testimonials, or logos; mark gaps for the user instead.
2. **Honor pinned direction.** Fixed colors, fonts, eras, references, and copy are requirements. Never replace them with your defaults.
3. **Use the design system.** Consume tokens and components from the active `DESIGN.md` / styles; no stray hex codes, one-off font stacks, or parallel tokens. Update the system only when the change intentionally changes it.
4. **Type with intent.** A clear type scale with deliberate hierarchy, sensible line length and leading, real weights and styles that exist in the loaded font, and no default-stack look unless the brief asks for it.
5. **Compose the layout.** Consistent spacing rhythm, an intentional grid or alignment logic, whitespace that groups content, and hierarchy a scanning eye can follow.
6. **Color with roles.** Distinct surface, text, border, and accent roles; contrast that meets WCAG AA (4.5:1 body text, 3:1 large text and UI boundaries); state colors that are not color-only signals.
7. **Motion with purpose.** Motion explains change or guides attention, stays short and interruptible, and respects `prefers-reduced-motion`. No looping decoration that competes with the task.
8. **Build real states.** Loading, empty, error, disabled, focus-visible, hover, active, long-content, and narrow-width states exist and are styled.
9. **Design every shipped size.** Mobile through desktop for web; the platform's real device sizes and safe areas for native. No horizontal scroll at the smallest shipped size unless intentional.
10. **Finish cleanly.** Remove debug artifacts, unused styles, placeholder lorem ipsum, and broken links before reporting done.

## Five-dimension critique rubric (degraded mode)

Score each dimension 0–5 and keep the rationale short. Use the toolkit's `reference/critique-rubric.md` when it is available.

| Dimension | What a 4–5 looks like |
| --- | --- |
| **Visual hierarchy** | One clear focal point; the eye lands where the intent is, then flows in a deliberate order. |
| **Typography** | Type scale, weights, measure, and leading serve the content and the mode. |
| **Color and contrast** | Palette roles are coherent; contrast passes AA; meaning is not carried by color alone. |
| **Layout and spacing** | Rhythm and alignment are consistent; density matches the mode; responsive behavior holds at shipped sizes. |
| **Craft and detail** | Real content, complete states, purposeful motion, no AI-generic filler, no visual or code leaks. |

Loop rule: fix what one look reveals, then look again. Stop when every dimension is at least 4 and no blocking audit issue remains, or after three iterations; report what still falls short.

## Audit baseline (degraded mode)

- **Accessibility:** semantic landmarks and headings, keyboard reachability, visible focus, form labels, alt text, sufficient contrast, no motion-triggered violations, correct `lang` and zoom behavior.
- **Responsive:** test at the smallest and largest shipped widths; check wrapping, overflow, tap targets, and sticky/fixed elements.
- **Performance:** no oversized unoptimized media, avoid layout-shifting font loads, defer non-critical scripts, keep animation off layout-triggering properties.
- **Production hygiene:** meta/title/description present, favicon and social image where relevant, 404/empty/error states handled, no console errors on load.
