# Prototype skills

Claude Code skills grouped by stage of work, one folder per stage. Each skill is a folder with a `SKILL.md`. To use one, copy its folder into `.claude/skills/` of a project or `~/.claude/skills/`.

Add a skill here whenever a change to any prototype follows a repeatable recipe (a layout rule, a data source, a publish step), so the next change, by anyone, follows it too.

**Always load [design-system](2-development/design-system/SKILL.md) first** (see `CLAUDE.md` at the repo root). Skills are grouped by the stage of work they serve, in order: Discovery → Development → Code review → QA → Deployment. Every skill starts with its section, a table of contents and previous/next links, and ends with links to the next skills.

## Contents

1. [Discovery](#discovery)
2. [Development](#development)
3. [Code review](#code-review)
4. [QA](#qa)
5. [Deployment](#deployment)

## Discovery

Frame the problem, agree on words, learn from users.

| #   | Skill                                                                             | Use it for                                                               |
| --- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| 1   | [product-terminology](1-discovery/product-terminology/SKILL.md)                   | One meaning for Platform, Product, Module, Feature, Capability, Workflow |
| 2   | [product-research](1-discovery/product-research/SKILL.md)                         | Plan research, prepare interviews, synthesise findings                   |
| 3   | [researcher-prompt-vocabulary](1-discovery/researcher-prompt-vocabulary/SKILL.md) | Research terms for insights, conclusions and prompts                     |

## Development

Design the flow, then build it on the design system.

| #   | Skill                                                                                                   | Use it for                                                                      |
| --- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 4   | [design-product-interface](2-development/design-product-interface/SKILL.md)                             | User flows, dense B2B screens, large forms and their states                     |
| 5   | [design-system](2-development/design-system/SKILL.md)                                                   | Design tokens, type, shapes, states and components (required for any UI)        |
| 6   | [frontend-design](2-development/frontend-design/SKILL.md)                                               | Distinctive, intentional visual direction for new UI or a redesign              |
| 7   | [colorize](2-development/colorize/SKILL.md)                                                             | Colour as hierarchy, meaning and atmosphere, with contrast checks               |
| 8   | [techno-minimalism-fintech-visual-style](2-development/techno-minimalism-fintech-visual-style/SKILL.md) | AXIOM visual style: stark fintech look, dark and light canvases                 |
| 9   | [verdant-dark-forest-style](2-development/verdant-dark-forest-style/SKILL.md)                           | Verdant visual style: dark forest look for environmental analytics              |
| 10  | [senior-ai-engineer](2-development/senior-ai-engineer/SKILL.md)                                         | Engineering standard: evidence over claims, explicit verification               |
| 11  | [decision-checker](2-development/decision-checker/SKILL.md)                                             | Settle state, retries and failure cases before coding, then a fix-and-test loop |
| 12  | [soul](2-development/soul/SKILL.md)                                                                     | Working character: helpful without filler, opinionated, resourceful             |
| 13  | [init-agents](2-development/init-agents/SKILL.md)                                                       | Create or tidy a minimal AGENTS.md / CLAUDE.md for a repo                       |

## Code review

Check the built UI and its visual quality before it ships.

| #   | Skill                                                                       | Use it for                                                                         |
| --- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 14  | [web-design-guidelines](3-code-review/web-design-guidelines/SKILL.md)       | Review UI code against the Vercel Web Interface Guidelines                         |
| 15  | [ux-audit](3-code-review/ux-audit/SKILL.md)                                 | Full UX audit of a website, with findings in business terms                        |
| 16  | [visual-design-references](3-code-review/visual-design-references/SKILL.md) | Focused design review and visual direction from references                         |
| 17  | [ds-conformance](3-code-review/ds-conformance/SKILL.md)                     | Check a prototype against the design system (`pnpm ds:check`) and bring it in line |

## QA

Test the result with real users.

| #   | Skill                                                | Use it for                                     |
| --- | ---------------------------------------------------- | ---------------------------------------------- |
| 18  | [usability-testing](4-qa/usability-testing/SKILL.md) | Plan usability tests and analyse their results |

## Deployment

Preview locally and publish to staging.

| #   | Skill                                                        | Use it for                                                             |
| --- | ------------------------------------------------------------ | ---------------------------------------------------------------------- |
| 19  | [prototype-changes](5-deployment/prototype-changes/SKILL.md) | Where prototype code lives, local draft preview, publishing to staging |
