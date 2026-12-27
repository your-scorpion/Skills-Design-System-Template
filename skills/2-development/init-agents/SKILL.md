---
name: init-agents
description: Create or tidy a minimal AGENTS.md / CLAUDE.md hierarchy for a project - analyse the codebase, detect scopes, write only non-obvious tooling and conventions, then validate. Use when the user asks to set up, generate, review, shorten or improve AGENTS.md, CLAUDE.md or agent instructions for a repo.
---

# Initialise AGENTS.md / CLAUDE.md

<!-- skill-map:top -->

> **DEVELOPMENT** · section 2 of 5, skill 10 of 10 · [All skills by section](../../README.md)  
> ← Previous: [soul](../soul/SKILL.md) · Next: [web-design-guidelines](../../3-code-review/web-design-guidelines/SKILL.md) →

**Contents**

- [Hard rules](#hard-rules)
- [Which file to write](#which-file-to-write)
- [Process](#process)
- [Next skills](#next-skills)

<!-- /skill-map -->

Write the small set of instructions an experienced developer on the project would write, split by scope so they load on demand. Adapted from rodrigorjsf/agent-engineering-toolkit at commit 8ab7364 (MIT, see `LICENSE`).

## Hard rules

- Every line must pass: "Would removing this cause the agent to make mistakes?" If not, cut it.
- No directory listings, codebase overviews or conventions the model already knows.
- No file over 200 lines. Aim for a root file of at most 40 lines and scope files of at most 30. These are ceilings: never pad a short file.
- One scope per file. No duplicated or contradictory instructions between files, including the user's global `~/.claude/CLAUDE.md`.
- Never write or change files before the user confirms.

## Which file to write

- Claude Code reads `CLAUDE.md`; most other agents read `AGENTS.md`.
- Follow what the repo already uses. If it has neither, put the content in `AGENTS.md` and add a `CLAUDE.md` beside it containing only `@AGENTS.md`. Do the same in each scope folder.
- "Config file" below means whichever of the two holds the content.

## Process

### 0. Preflight

Look for `AGENTS.md`, `CLAUDE.md`, `.claude/CLAUDE.md` and `.claude/rules/` at the root and in subfolders.

- **None exist:** create mode.
- **Any exist:** improve mode. Tell the user, read them all, and run the same phases, but propose edits to the existing files instead of new ones. Keep project-specific knowledge, custom commands, and security or compliance notes. List every line you would remove and why.

### 1. Analyse the codebase

Follow `references/codebase-analyzer.md`. Report only what is non-standard.

### 2. Detect scopes

Follow `references/scope-detector.md`. A simple single-package project has no extra scopes.

### 3. Draft

Read `references/progressive-disclosure-guide.md`, `references/what-not-to-include.md` and `references/context-optimization.md`. Using only findings from phases 1 and 2, fill:

- Root: `assets/templates/root-agents-md.md`
- Each scope: `assets/templates/scoped-agents-md.md`, only what differs from root
- Domain docs: `assets/templates/domain-doc.md`, only for non-standard patterns

Remove empty sections and all template comments from the output.

### 4. Validate

Run the loop in `references/validation-criteria.md` on every file, at most 3 times. If something still fails, show the user what and why. Check that every command and path mentioned really exists.

### 5. Present, then write

Show the drafts (or a diff in improve mode), the evidence for each file, line counts and any fixes made. Ask for confirmation, then write.

---

<!-- skill-map:next -->

## Next skills

- **Next:** [web-design-guidelines](../../3-code-review/web-design-guidelines/SKILL.md) (Code review): Review UI code against the Vercel Web Interface Guidelines
- [All skills by section](../../README.md)

<!-- /skill-map -->
