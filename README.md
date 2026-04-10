# DDD Agent Skill

Pragmatic Domain-Driven Design skill for AI coding agents.

This repository packages a reusable skill for agents such as Codex and OpenCode. It helps agents apply DDD only when domain complexity is real, then constrain implementation through explicit language, bounded contexts, aggregates, invariants, and anti-corruption boundaries.

## Why This Exists

Most "DDD for agents" guidance fails in one of two ways:
- it is too theoretical and does not change agent behavior
- it forces DDD vocabulary onto simple CRUD work where it adds noise

This skill takes the opposite approach:
- reject DDD when the task is simple
- require a short domain brief before coding
- keep the agent inside one bounded context at a time
- make invariants and translations explicit
- pair well with quality-gated workflows such as `mcp-as-a-judge`

## What The Skill Enforces

- domain goal before implementation
- ubiquitous language instead of accidental synonyms
- bounded context boundaries
- aggregate roots and invariants
- application service vs domain service separation
- anti-corruption layers for external systems
- explicit reasoning when DDD is not justified

## Design Principles

This skill is based on two inputs:

1. Classic DDD guidance
- Martin Fowler on ubiquitous language, bounded contexts, domain events, and anemic models
- Microsoft guidance on domain analysis and DDD-oriented service boundaries

2. Agentic coding practice
- agents do better when architecture context is explicit, short, and scoped
- agents degrade quickly when they edit across multiple contexts without contracts
- overstuffed global instructions hurt more than they help
- "context engineering" is usually more valuable than vague "be architectural" prompts

## Research Summary

There is not yet a large, clean body of public evidence specifically called "DDD for agents". The useful signal is adjacent:

- users report better outcomes when coding work is split into architecture, implementation, and debugging stages instead of one free-form prompt
- long-running agent projects benefit from "tests + architecture context + expected behavior", not just feature requests
- teams get substantial value from lightweight architecture artifacts such as `AGENTS.md`, dependency maps, and service ownership notes
- too many always-on rules in global instruction files create context bloat and reduce compliance

That leads to a practical conclusion:

For agents, DDD is most useful as a boundary-setting protocol, not as a ceremony-heavy architecture religion.

## Installation

### Codex

Link the repo into your Codex skills directory:

```bash
ln -s /absolute/path/to/ddd-agent-skill ~/.codex/skills/ddd-workflow
```

### OpenCode

Link the repo into your shared skills directory:

```bash
ln -s /absolute/path/to/ddd-agent-skill ~/.agents/skills/ddd-workflow
```

## Usage

Ask the agent to use the skill explicitly:

```text
Use $ddd-workflow for this feature.
```

For high-discipline work, use the stricter companion skill:

```text
Use $ddd-workflow-strict for this feature.
```

Typical good fits:
- order lifecycles and payment policies
- subscription state machines
- fulfillment workflows
- internal/external domain translation
- multi-team systems with overloaded terminology

Typical bad fits:
- one-off scripts
- admin panels with plain CRUD
- thin wrappers over provider SDKs

## Recommended Pairing

For high-risk work, pair this skill with [`$judge-workflow`](/Users/dov/.codex/skills/judge-workflow/SKILL.md):
- `ddd-workflow` defines the architecture lens
- `judge-workflow` enforces staged validation

## Repository Layout

- [`SKILL.md`](./SKILL.md): the skill itself
- [`strict-skill/SKILL.md`](./strict-skill/SKILL.md): stricter companion workflow
- [`templates/domain-brief.md`](./templates/domain-brief.md): pre-implementation domain brief
- [`templates/context-map.md`](./templates/context-map.md): bounded context map template
- [`templates/aggregate-review.md`](./templates/aggregate-review.md): aggregate and invariant review
- [`examples/`](./examples): practical usage examples
- [`references/ddd-best-practices.md`](./references/ddd-best-practices.md): DDD heuristics and references
- [`agents/openai.yaml`](./agents/openai.yaml): UI metadata for compatible clients

## Sources

DDD references:
- [Ubiquitous Language](https://martinfowler.com/bliki/UbiquitousLanguage.html)
- [Bounded Context](https://martinfowler.com/bliki/BoundedContext.html)
- [Domain Event](https://martinfowler.com/bliki/DomainEvent.html)
- [Anemic Domain Model](https://martinfowler.com/bliki/AnemicDomainModel.html)
- [Domain analysis for microservices](https://learn.microsoft.com/azure/architecture/microservices/model/domain-analysis)
- [DDD-oriented microservice](https://learn.microsoft.com/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice)

Agentic coding references and discussion:
- [r/AI_Agents: architecture and coding stage split](https://www.reddit.com/r/AI_Agents/comments/1od50u1/anyone_else_feel_like_theyre_spending_more_time/)
- [r/vibecoding: long-running project with architecture context plus tests](https://www.reddit.com/r/vibecoding/comments/1qhww5m/i_spent_months_building_a_compiler_with_llm/)
- [r/vibecoding: software engineering process still matters with agents](https://www.reddit.com/r/vibecoding/comments/1se9a4v/the_software_engineering_process_doesnt_change/)
- [r/ClaudeAI: architectural context via repo graph and CLAUDE.md](https://www.reddit.com/r/ClaudeAI/comments/1sgae0h/giving_claude_code_architectural_context_via_a/)
- [r/ClaudeAI: too much instruction text can reduce compliance](https://www.reddit.com/r/ClaudeAI/comments/1s5x7f1/frustration_with_claude_not_following_instructions/)

## License

Add a license before publishing broadly.
