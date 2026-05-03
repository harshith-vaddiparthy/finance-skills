# Contributing

Thanks for helping make Finance Skills sharper.

## Add Or Edit A Skill

Each skill should live at:

```text
skills/<skill-name>/SKILL.md
```

Use this shape:

```markdown
---
name: short-skill-name
description: Use when ...
---

# Human-Readable Skill Name

Brief purpose.

## Inputs

## Workflow

## Output

## Guardrails
```

## Review Checklist

- The description clearly says when an agent should use the skill.
- The workflow is specific enough to guide a real task.
- The output format is useful to a finance operator.
- Guardrails prevent irreversible actions, unsupported accounting conclusions, and customer-trust mistakes.
- Source references, assumptions, and approval needs are explicit.

## Style

- Be concise.
- Use practical finance language.
- Prefer checklists and tables over long prose.
- Keep customer-facing draft language calm and factual.
- Move long examples into `references/` only when they are needed.
