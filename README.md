# skills

A collection of agent skills. Each skill lives in its own directory under
`skills/` and is defined by a `SKILL.md` file with YAML frontmatter (`name`,
`description`) followed by the skill's instructions.

## Installation

Install these skills with:

```bash
npx skills add aginev/agent-skills
```

## Available skills

| Skill | Description |
| --- | --- |
| [`commit`](skills/commit/SKILL.md) | Split the working-tree changes into small, logical git commits, show the plan, and commit only after the user confirms. |
| [`critically-evaluate`](skills/critically-evaluate/SKILL.md) | Get an adversarial second opinion on a design doc, ADR, RFC, spec, or plan by running OpenAI's Codex CLI against it, then having Claude critically review Codex's feedback point by point. |
| [`game-bitmap-font`](skills/game-bitmap-font/SKILL.md) | Create and refine game bitmap fonts matched to a game's style and screenshot, including a BMFont descriptor, transparent PNG atlas, and visual preview. |
| [`prd`](skills/prd/SKILL.md) | Write or update a product requirements document (PRD) for a feature through a one-question-at-a-time interview, with prototypes and an optional task split. |

## Structure

```
skills/
  <skill-name>/
    SKILL.md        # frontmatter + instructions
    references/     # optional: templates and docs the skill reads on demand
    evals/          # optional: evals.json with test prompts and assertions
```

## Adding a skill

1. Create a new directory under `skills/` named after the skill.
2. Add a `SKILL.md` with frontmatter:

```markdown
---
name: my-skill
description: >-
  When and why an agent should trigger this skill.
---

# My skill

Instructions the agent follows when the skill is invoked.
```

3. Write the description so it clearly states the triggers and the deliverable —
   the agent uses it to decide when to reach for the skill.
