---
name: product-terminology
description: Universal product vocabulary (Platform, Product, Module, Feature, Capability, Workflow). Use whenever naming, describing, structuring or planning anything in a prototype, roadmap, spec, deck, report or prompt, so these words keep one meaning everywhere.
---

# Product terminology

<!-- skill-map:top -->

> **DISCOVERY** · section 1 of 5, skill 1 of 3 · [All skills by section](../../README.md)  
> Next: [product-research](../product-research/SKILL.md) →

**Contents**

- [Rules](#rules)
- [Next skills](#next-skills)

<!-- /skill-map -->

Use these words with exactly these meanings, from the biggest level to the smallest. When a request uses one of them loosely, map it to the right term, and say so if the choice changes what gets built.

| Term           | Definition                                                                                                                |
| -------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Platform**   | The shared foundation every customer gets.                                                                                |
| **Product**    | What we sell to a specific type of customer to solve a problem. A product has its own roadmap, owner and success metrics. |
| **Module**     | Something the customer can buy and switch on or off.                                                                      |
| **Feature**    | Helps a user complete a job or answer a question. Typically a feature = data + model + UI, but not always.                |
| **Capability** | Data + model: what the platform can compute or know, without the UI. A feature puts a capability in front of a user.      |
| **Workflow**   | A sequence of steps a user follows to reach an outcome. It can use features from several modules.                         |

## Rules

- Do not call a feature a product, or a module a feature: check whether it is sold on its own (product), switched on or off (module), or used inside a job (feature).
- Anything every customer gets is platform, never a module.
- A capability has no UI. If it has a screen, it is a feature.
- A workflow crosses modules. If every step lives in one module, check whether it is really a single feature.
- In prototypes, menus and page titles, name things by the user's job (features, workflows), not by the platform plumbing (capabilities).

---

<!-- skill-map:next -->

## Next skills

- **Next:** [product-research](../product-research/SKILL.md) (Discovery): Plan research, prepare interviews, synthesise findings
- **Next section, Development:** [design-product-interface](../../2-development/design-product-interface/SKILL.md): User flows, dense B2B screens, large forms and their states
- [All skills by section](../../README.md)

<!-- /skill-map -->
