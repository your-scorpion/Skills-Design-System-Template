---
name: design-system
description: Load at the start of EVERY task in this repo, before reading or writing code — every prototype, page, component, style, chart, modal, menu, copy or review is built on the design system. Its tokens, type, shapes, states and 88 components (from `@/prototypes/ds`) are the only allowed values; never one-off colours, fonts or sizes.
---

# Design system — requirements

<!-- skill-map:top -->

> **DEVELOPMENT** · section 2 of 5, skill 2 of 10 · [All skills by section](../../README.md)  
> ← Previous: [design-product-interface](../design-product-interface/SKILL.md) · Next: [frontend-design](../frontend-design/SKILL.md) →

**Contents**

- [Must](#must)
- [Colour](#colour)
- [Type](#type)
- [Shape, size, elevation, states](#shape-size-elevation-states)
- [Components (88)](#components-88)
- [Content](#content)
- [Decks](#decks)
- [Next skills](#next-skills)

<!-- /skill-map -->

Source of truth: the **design system** artifact (synced from its Figma file). Read `project/tokens.json`, `project/README.md` and `project/components/<Name>/README.md` there when you need a value or a component's anatomy. If a value below disagrees with the artifact, the artifact wins.

The interface is calm and map-first: quiet warm neutrals, one deep green for action, colour reserved for data and status.

## Must

1. **Tokens only.** Every colour, spacing, radius, shadow and size comes from a token (CSS variable `--<token-name>`). No hex values, no ad-hoc px for spacing/radius in new code. If no token fits, say so instead of inventing one.
2. **Both themes.** Everything must work in Brand Light and Brand Dark — use the semantic token, never the light hex. Text on a `brand-primary` or `bg-contrast` fill is `text-inverse`.
3. **Use the DS component** when one exists (list below) instead of building a look-alike. Icons: `DS.Icon`, line, 16/20/24px, 1.5px stroke, `text-primary` or `neutral-strong`, brand green only when active.
4. **In code, use the shared layer:** `import { DS_ROOT, DS } from '@/prototypes/ds'` gives the tokens (scoped to `DS_ROOT`) and all 88 components, typed. Run `pnpm ds:check <module>` to see what is still off the system; the [ds-conformance](../../3-code-review/ds-conformance/SKILL.md) skill has the migration recipe.
5. **Check before publishing** on the local draft (http://localhost:5180/general/home), in light and dark, against the rules below.

## Colour

| Role                | Tokens                                                                                                                                                                                               |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Grounds             | `bg-primary` (page), `bg-surface` (panels, rails), `bg-surface-subtle` (grouped rows, table headers), `bg-surface-strong` (selected rows), `bg-elevated` (cards, popovers, sheets)                   |
| Inverse / over maps | `bg-contrast` (tooltips, dark callouts; solid brand button on light), `bg-ever-dark` (map chrome, media; stays dark)                                                                                 |
| Action              | `brand-primary` / `brand-hover` / `brand-pressed` — the **only** action colour: primary buttons, active tabs, selection, checkmarks                                                                  |
| Status              | `status-info`, `status-success`, `status-warning`, `status-error` (+ `-hover`, `-subtle`) — state only, never decoration. `status-success` not as body text on light; `status-warning` never as text |
| Data categories     | `tint-blue` (water), `tint-teal` (mangrove, coastal), `tint-red` (violations), `tint-yellow` (pending, desert), `tint-green` (vegetation, healthy)                                                   |
| Text                | `text-primary`, `neutral-strong` (strong secondary, icons), `neutral-muted` (captions, placeholder), `text-link`, `text-inverse`, `text-always-white` (over imagery)                                 |
| Lines               | `border-default` hairline, `border-focus` (2px focus ring)                                                                                                                                           |

Legacy names (`legacy-*`, Figma `foreground/*`, `border/1–3`, `text/2–3`) resolve but must not be used in new work.

## Type

- **Manrope** for titles (SemiBold 600, `title-0`…`title-8`: 16/20 → 64/80) and running text (Regular, `text--3`…`text-2`: 10–20px).
- **Inter Medium** for controls: buttons (`button-s/m/l` 12/14/16px), inputs, chips, table cells; `body` 14/20.
- Sentence case everywhere: buttons, titles, tabs.

## Shape, size, elevation, states

- Radius: `radius-default` 4px (inputs, cards, menus), `radius-sm` 8px (sheets, dialogs), `radius-pill` (buttons, chips, segmented controls, FAB, split buttons), `radius-none` (tables, full-bleed panels), `radius-xs` 2px (checkboxes). The artifact's README and tokens disagree on buttons (8px vs pill): follow the component's own README.
- Control heights: `size-sm` 24 / `size-md` 32 (default) / `size-lg` 44 (touch minimum on mobile). Navigation 48 / 64.
- Spacing: `dim-*` steps — 2, 4, 6, 8, 10, 12, 14, 16 (card padding), 20 (panel padding), 24 (sheet padding), 32 (page section gap).
- Elevation: flat with `border-default` hairlines. `shadow-sm` only for menus, popovers, floating map controls; `shadow-md` only for dialogs and sheets.
- States: hover and pressed are overlay layers (`overlay-hover`, `overlay-pressed`; on brand/contrast fills `overlay-inverse-*`) over the fill, not new colours. Disabled = `opacity-disabled` (50%). Focus = 2px `border-focus` ring. Dialog/sheet backdrop = `overlay-scrim`.
- Layout limits: dialogs `modal-max-sm/md/lg` (512/768/1504), alerts `alert-max-*` (640/800/960).

## Components (88)

Use these before building anything new:

- **Actions:** Action, ActionBar, ActionMenu, Button, ButtonGroup, SplitButton, Fab, Link
- **Inputs & pickers:** TextInput, TextArea, InputNumber, InlineEditable, Select, Combobox, Autocomplete, Dropdown, DatePicker, InputDatePicker, TimePicker, InputTimePicker, InputTimeZone, TimeSwapper, ColorPicker, Slider, DragDropUploadInput, InputMessage, Label
- **Selection:** Checkbox, RadioButton, RadioButtonGroup, Switch, Chip, ChipGroup, SegmentedControl, Tabs, Filter, Swatch, SwatchGroup, Rating
- **Indicators:** Status, Tag, Avatar, Progress, Meter, Loader, Stepper, DotStepperEffort, Pagination
- **Alerts & overlays:** Alert, Notice, Dialog, Sheet, Popover, Tooltip, Menu, Scrim, ErrorPlaceholder
- **Containers:** Card, Tile, Block, Panel, Accordion, Carousel, Divider, ScrollArea, PromoBanner, PromoHero, PricingComparisonTable
- **Data:** Table, List, Tree, SortHandle, Flow
- **Map-first shell:** Shell, ShellPanel, LayerItem, MapMarker, MapPhotoMarker, MiniMap, Compass, MapInfoBar

## Content

- Write like a field scientist briefing a planner: plain, specific, with units. "Canopy cover −4.2% since March", not "Significant decline detected".
- Name what the user recognises (areas, layers, permits, violations, tiers), not datasets or pipelines. See also [[product-terminology]].
- Figures carry units and currency: "40–120 AED per ha / yr".

## Decks

Brand Light by default, cover included; backgrounds `bg-primary` / `bg-surface-subtle` only; `brand-primary` for accents, never a full slide background; Brand Dark only when asked.

---

<!-- skill-map:next -->

## Next skills

- **Next:** [frontend-design](../frontend-design/SKILL.md) (Development): Distinctive, intentional visual direction for new UI or a redesign
- **Next section, Code review:** [web-design-guidelines](../../3-code-review/web-design-guidelines/SKILL.md): Review UI code against the Vercel Web Interface Guidelines
- [All skills by section](../../README.md)

<!-- /skill-map -->
