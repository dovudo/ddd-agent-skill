---
name: ddd-workflow
description: Use when the task involves a complex business domain, domain rules, multiple subdomains, aggregate consistency, bounded contexts, anti-corruption layers, or explicit Domain-Driven Design decisions. Do not use for simple CRUD or low-complexity glue code unless the user explicitly asks for DDD.
---

# DDD For Agents

Use this skill when the work depends on domain modeling, domain language, and architectural boundaries rather than simple data transport or UI plumbing.

The goal is pragmatic DDD for AI coding agents:
- use DDD only when domain complexity is real
- turn domain knowledge into explicit agent constraints
- keep context small by working one bounded context at a time
- keep invariants, contracts, and translations visible

## When To Use

Use this skill when:
- the user asks for DDD, bounded contexts, aggregates, ubiquitous language, or Clean Architecture
- the feature has non-trivial business rules, policies, workflows, lifecycle constraints, or consistency boundaries
- the same term means different things in different parts of the system
- the task crosses internal domain logic and external APIs, legacy systems, or provider schemas

Do not use this skill by default for:
- thin wrappers over external APIs
- simple admin CRUD
- format conversion tasks
- one-off scripts with little business logic

If the task is mostly CRUD, say that DDD is overkill and use simpler architecture.

## Core Principle

DDD helps agents most when it reduces ambiguity.

Do not ask the agent to "do DDD". Ask it to make these things explicit:
- the domain language
- the bounded contexts
- the aggregate invariants
- the contracts between contexts
- the translation points at external boundaries

If those are missing, the agent will usually produce code that works locally but leaks concepts across layers and contexts.

## Required Pre-Implementation Output

Before implementation, write these five items:

1. Domain goal
What business capability is being implemented.

2. Ubiquitous language
The core terms and exact meanings. Normalize synonyms and reject ambiguous vocabulary.

3. Bounded contexts
Where terms, rules, ownership, or lifecycle differ.

4. Invariants
What must always remain true inside each aggregate or transactional boundary.

5. Integration edges
Where anti-corruption or translation is required between internal models and external contracts.

If you cannot name the invariants or context boundaries, do not pretend the design is DDD yet.

## Agent Workflow

1. Decide whether DDD is justified.
Use DDD only if domain complexity is real. If not, say so explicitly.

2. Build a short domain brief.
Capture the domain goal, glossary, contexts, invariants, and integration edges before touching code.

3. Pick one bounded context for the current change.
Do not freely mutate multiple contexts in one pass unless the task explicitly requires it.

4. Identify aggregate roots and invariants.
Keep aggregates as small as the consistency boundary allows.

5. Separate domain logic from orchestration.
Application services coordinate use cases, repositories, side effects, and external calls. Domain logic stays in the domain model.

6. Translate at boundaries.
External DTOs, provider payloads, and persistence models should not leak directly into the core domain.

7. Use domain events deliberately.
Emit events for important business facts, especially when consequences cross aggregate or context boundaries.

8. Re-check boundary integrity before finishing.
Look for language drift, layer violations, and accidental cross-context coupling.

## Hard Rules

- Do not create repositories, factories, events, aggregates, or policies unless they have a concrete job.
- Do not let ORM models define the domain language.
- Do not push business rules into controllers, handlers, routes, UI components, or random utility files.
- Do not make aggregates larger than the actual consistency boundary.
- Do not force DDD vocabulary into tasks that do not need it.
- Do not change multiple bounded contexts without naming the context map and contract impact.

## Review Checklist

Before declaring the work complete, check:
- Can the core domain be explained without mentioning framework classes?
- Are invariants enforced in the domain layer, not only in handlers or tests?
- Does each bounded context own its own language and rules?
- Are provider DTOs and persistence models translated before reaching core domain code?
- Would removing the ORM leave the core model mostly intact?
- Did the change stay within one bounded context, or is the context map explicitly documented?

## Output Expectations

When using this skill, prefer outputs that include:
- a short domain glossary
- a bounded context map
- an aggregate and invariant list
- application service flow
- anti-corruption decisions
- explicit reasons for not using DDD in the parts that do not need it

## Notes For Agentic Coding

The best results usually come from pairing this skill with a verification workflow such as [`$judge-workflow`](/Users/dov/.codex/skills/judge-workflow/SKILL.md):
- this skill defines the architecture lens
- Judge enforces staged validation for plan, code, tests, and completion

Read [ddd-best-practices.md](./references/ddd-best-practices.md) for deeper heuristics, anti-patterns, and source-backed rationale.
