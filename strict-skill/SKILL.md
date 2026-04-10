---
name: ddd-workflow-strict
description: Use when the user explicitly wants strict DDD discipline, architectural checkpoints before coding, or when the domain is complex enough that the agent must not free-run across contexts. Prefer this over the standard DDD skill for high-risk domain work.
---

# DDD For Agents Strict

Use this skill when the task needs strong architecture discipline before implementation.

This skill is stricter than `ddd-workflow`:
- no implementation before a written domain brief
- no cross-context edits without an explicit context map
- no aggregate modeling without named invariants
- no completion without a boundary leak review

## Required Flow

1. Decide whether DDD is justified.
If not, say so and stop using this skill.

2. Produce a domain brief.
Use [domain-brief.md](../templates/domain-brief.md).

3. Produce a context map when more than one context is involved.
Use [context-map.md](../templates/context-map.md).

4. Review each aggregate before implementation.
Use [aggregate-review.md](../templates/aggregate-review.md).

5. Implement one bounded context at a time.
If a second context must change, document the contract and translation.

6. Perform a boundary leak review before finishing.
Check for:
- provider DTOs leaking inward
- ORM models defining domain language
- business rules outside the domain
- accidental cross-context coupling

## Hard Stop Rules

- Do not start coding before the domain brief exists.
- Do not create an aggregate without naming its invariants.
- Do not update multiple contexts in one pass without an explicit context map.
- Do not accept framework or provider naming as the domain language.
- Do not declare the task complete without a boundary review summary.

## Recommended Pairing

For risky work, combine this skill with [`$judge-workflow`](/Users/dov/.codex/skills/judge-workflow/SKILL.md).

## Examples

Read:
- [01-when-ddd-is-overkill.md](../examples/01-when-ddd-is-overkill.md)
- [02-single-bounded-context.md](../examples/02-single-bounded-context.md)
- [03-cross-context-change.md](../examples/03-cross-context-change.md)
- [04-anti-corruption-layer.md](../examples/04-anti-corruption-layer.md)
