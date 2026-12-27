---
name: prototype-changes
description: 'Use for ANY change to any prototype in the hub: where its code lives, previewing on the local draft at http://localhost:5180/general/home, the house rules, and publishing to staging.'
---

# Changing a prototype

<!-- skill-map:top -->

> **DEPLOYMENT** · section 5 of 5, skill 1 of 1 · [All skills by section](../../README.md)  
> ← Previous: [usability-testing](../../4-qa/usability-testing/SKILL.md)

**Contents**

- [1. Work against the local draft](#1-work-against-the-local-draft)
- [2. Find where the change goes](#2-find-where-the-change-goes)
- [3. House rules (apply to every prototype)](#3-house-rules-apply-to-every-prototype)
- [4. Publish to staging](#4-publish-to-staging)
- [Next skills](#next-skills)

<!-- /skill-map -->

## 1. Work against the local draft

The draft is the local dev server. Every change is checked there before it is published.

- Draft: **http://localhost:5180/general/home** (hub index: http://localhost:5180/proto)
- Start it from the hub worktree if it is not running: `pnpm dev --port 5180 --strictPort`
- Open the draft after each change and check the page you touched, then the pages next to it (menu, panels, map).

## 2. Find where the change goes

| Prototype                               | Code                                                                     | Branch                        |
| --------------------------------------- | ------------------------------------------------------------------------ | ----------------------------- |
| General | `public/proto-assets/general/index.html` (one large self-contained page) | `proto/general`               |
| Any other prototype                     | `src/prototypes/<slug>/manifest.tsx` → its module under `src/modules/`   | the `branch:` in its manifest |

Edit on the prototype's own branch, not on `proto/hub`. The hub only merges prototype branches.

## 3. House rules (apply to every prototype)

- Reports and data pages are full pages: no map, no "Open layers" button, no Split / List / Map switch.
- The side panel has one width on every page; a width the user drags is remembered (`localStorage` key `app.panelW`).
- Left menu: groups are accordions, collapsed by default; Catalog items live under **More** (hover submenu); no horizontal scroll; hover is white.
- In every product, **Notifications** comes right after **Overview**.
- Switching a filter inside a page (e.g. Overview region chips) animates the content only, never the whole panel.
- Follow the **design-system** skill: DS components (`nb-button`, `nb-chip`, …) and tokens (`--brand-primary`, `--border-default`, …) only, no one-off styles; works in light and dark.
- Every prototype draws its tokens and components from `@/prototypes/ds` (`DS_ROOT` on its root, `DS.*` components), never from its own palette or its own Button/Chip/Tabs. New UI must not add `pnpm ds:check` findings; see the **ds-conformance** skill.

When a new rule is agreed, add it to this list.

## 4. Publish to staging

1. Run `pnpm ds:check --all --baseline`; it must pass (no prototype further from the design system). If you reduced findings, also run `pnpm ds:check --all --update-baseline` and commit the baseline.
2. Commit on the prototype branch and push it.
3. From a clean `proto/hub` worktree: `scripts/proto-publish.sh <branch>` — merges the branch into `proto/hub`, stamps its last-updated date, pushes, and comments `/deploy` on the hub PR.
4. About 7 minutes later the change is on the staging hub.

If the change was first made in a Claude artifact, replay the same edits onto `public/proto-assets/general/index.html`: the artifact is too large to download whole.

---

<!-- skill-map:next -->

## Next skills

- [All skills by section](../../README.md)

<!-- /skill-map -->
