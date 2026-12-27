---
name: ds-conformance
description: "Use whenever a prototype's UI is added, restyled or reviewed, and before every publish to staging. Checks a prototype against the design system with `pnpm ds:check`, then brings it in line: one shared token layer and component set (`@/prototypes/ds`) instead of per-prototype palettes, buttons and chips. Use it too when prototypes look inconsistent with each other."
---

# Design-system conformance

<!-- skill-map:top -->

> **CODE REVIEW** · section 3 of 5, skill 4 of 4 · [All skills by section](../../README.md)  
> ← Previous: [visual-design-references](../visual-design-references/SKILL.md) · Next: [usability-testing](../../4-qa/usability-testing/SKILL.md) →

**Contents**

- [Why prototypes drift](#why-prototypes-drift)
- [1. The shared layer](#1-the-shared-layer)
- [2. Run the check](#2-run-the-check)
- [3. Fix what it finds](#3-fix-what-it-finds)
- [4. Migrate a whole prototype](#4-migrate-a-whole-prototype)
- [5. Verify and update the baseline](#5-verify-and-update-the-baseline)
- [Next skills](#next-skills)

<!-- /skill-map -->

The [design-system](../../2-development/design-system/SKILL.md) skill says what the system is. This skill makes it hold: it measures how far each prototype is from the system and gives the recipe for closing the gap, one prototype at a time.

## Why prototypes drift

Each prototype was started on its own, so each grew its own `ui.tsx` (Button, Chip, Tabs…), its own palette (`--ink2`, `--mut`, `--line` with hex values) and its own fonts. Same names, slightly different values: that is the inconsistency people see between prototypes on staging. The fix is to make every prototype draw from **one** source: the vendored design system in `src/prototypes/ds/`.

## 1. The shared layer

```ts
import { DS_ROOT, DS } from '@/prototypes/ds';

<div className={cn(DS_ROOT, 'my-root')}>          // tokens apply inside this element only
  <DS.Button appearance="solid">Save</DS.Button>
</div>
```

| File                                    | What it is                                                                                                     |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `src/prototypes/ds/index.ts`            | Entry: `DS_ROOT` (the `nb-ds` class) and `DS` (88 components, typed)                                      |
| `src/prototypes/ds/tokens.css`          | Generated from `source/tokens.json`: every colour (light + dark), spacing, radius, shadow, font and type style |
| `src/prototypes/ds/vendor/`             | The artifact's `bundle.js`, `bundle.css` and `index.d.ts`. Never edit; re-sync instead                         |
| `src/prototypes/ds/SOURCE.md`           | Artifact, version and how to re-sync                                                                           |
| `scripts/ds/check.mjs`, `baseline.json` | The checker and the per-prototype counts it must not exceed                                                    |

Tokens are scoped to `.nb-ds`, not `:root`, because the app's own `globals.css` still differs from the DS in 26 tokens; scoping keeps the rest of the app unchanged.

Dark mode: `.dark .nb-ds`, `.nb-ds.dark` or `.nb-ds[data-theme='dark']`.

## 2. Run the check

```bash
pnpm ds:check planner              # one prototype (module folder name)
pnpm ds:check --all --baseline     # every prototype; fails if any got worse (run before publishing)
pnpm ds:check palm --list          # every finding with file:line
```

| Finding     | Means                                                                                                        | Fix                                                            |
| ----------- | ------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------- |
| `hex`       | A literal colour in CSS/TSX                                                                                  | The semantic token for its role (table below)                  |
| `palette`   | A private variable set to a raw value (`--mut: #6b6b6b`)                                                     | Alias it to a token (`--mut: var(--neutral-muted)`)            |
| `unknown`   | A `var(--x)` that is neither a DS token nor defined in the module                                            | Use the DS name, or define it                                  |
| `duplicate` | An exported component that re-implements a DS one (Btn, Chips, Tabs, Note, Pill, Steps, Bar, Modal, Toggle…) | Make it a thin wrapper over `DS.*`, or delete it          |
| `font`      | A font family other than the DS families                                                                     | `var(--font-body)`, `var(--font-title)`, `var(--font-display)` |
| `root`      | The module never imports `@/prototypes/ds`                                                                   | Import it and put `DS_ROOT` on the root element                |

Exceptions: put `ds-allow: <reason>` in a comment on the line. Use it only where the value cannot be a CSS variable or is data, not UI: MapLibre/Terra Draw paint, data ramps, legend swatches that must match map paint, brand artwork. A file named `brand.ts` is skipped.

## 3. Fix what it finds

Map a raw colour by **what it does**, not by the nearest hex:

| Role                               | Token                                                                    |
| ---------------------------------- | ------------------------------------------------------------------------ |
| Body text / secondary / muted      | `text-primary` / `text-secondary` / `neutral-muted`                      |
| Text on brand or dark fills        | `text-inverse` (`text-always-white` over maps and media)                 |
| Page / panel / card / selected row | `bg-primary` / `bg-surface` / `bg-elevated` / `bg-surface-strong`        |
| Lines                              | `border-default` (`border-strong` for emphasis)                          |
| The one action colour              | `brand-primary` (`-hover`, `-pressed`)                                   |
| State                              | `status-info` / `-success` / `-warning` / `-error` (+ `-subtle` grounds) |
| Category tints                     | `tint-blue`, `tint-teal`, `tint-green`, `tint-yellow`, `tint-red`        |
| Shadows / radius / spacing         | `shadow-sm                                                               | md  | lg`, `radius-_`, `dim-_` |

Components: keep the prototype's API, change the inside. Callers do not move.

| Local                               | DS                                            | Notes                                                        |
| ----------------------------------- | --------------------------------------------- | ------------------------------------------------------------ |
| `Btn` p/s/g                         | `Button` solid / outline-fill / transparent   | `palette="green"`, `big` → `scale="l"`, icon node via `icon` |
| `Chips`                             | `ChipGroup selectionMode="single"` + `Chip`   | needs a `label` for the group                                |
| `Tabs`                              | `Tabs` with `items` and `hideContent`         |                                                              |
| `Note`                              | `Notice` (`kind` info/success/warning/danger) |                                                              |
| `Pill`/`Badge`                      | `Tag` (`tone`)                                |                                                              |
| `Steps`                             | `Stepper interactive={false}`                 | items: `{ heading, state: 'complete' }`                      |
| `Bar`                               | `Progress`                                    |                                                              |
| `Modal`/`Drawer`/`Toggle`/`Spinner` | `Dialog` / `Sheet` / `Switch` / `Loader`      |                                                              |

Read `src/prototypes/ds/vendor/ds.types.d.ts` for props: every prop is documented there.

## 4. Migrate a whole prototype

One prototype per PR, in this order, checking the draft after each step:

1. **Root.** `import { DS_ROOT } from '@/prototypes/ds'`; add `DS_ROOT` to the root element's class.
2. **Palette.** Rewrite the root block's private variables as aliases of DS tokens. Everything that uses them follows at once; this clears most `palette` findings.
3. **Hex.** Remap the remaining literals by role (table above); mark data and map paint with `ds-allow`.
4. **Components.** Turn duplicates into wrappers over `DS`; delete unused ones.
5. **Fonts.** `var(--font-body)` on the root; titles `var(--font-title)`.

Reference migration: `src/modules/planner` (239 findings → 0). Compare its `planner.css` root block and `ui.tsx`.

## 5. Verify and update the baseline

- `pnpm typecheck`, `pnpm lint`, `pnpm ds:tokens --check`.
- The draft (http://localhost:5180), in light and dark: the pages you touched and their neighbours. Expect small shifts (DS fonts, DS button heights); anything else is a mistake.
- `pnpm ds:check <module>` shows fewer findings; then `pnpm ds:check --all --update-baseline` and commit `scripts/ds/baseline.json` with the change. The baseline only ever goes down.

<!-- skill-map:next -->

## Next skills

- **Before publishing:** [prototype-changes](../../5-deployment/prototype-changes/SKILL.md) (Deployment)
- **Next:** [usability-testing](../../4-qa/usability-testing/SKILL.md) (QA): Plan usability tests and analyse their results
- [All skills by section](../../README.md)

<!-- /skill-map -->
