---
name: ddd-workflow
description: Use when the task involves a complex business domain, domain rules, multiple subdomains, aggregate consistency, bounded contexts, anti-corruption layers, or explicit Domain-Driven Design decisions. Do not use for simple CRUD or low-complexity glue code unless the user explicitly asks for DDD.
---

# DDD Workflow

Use this skill when the system behavior depends on domain modeling, not just data transport or UI plumbing.

The goal is pragmatic DDD:
- apply strategic and tactical patterns where they reduce domain complexity
- avoid fake DDD on simple CRUD tasks
- keep boundaries, invariants, and language explicit

## When To Use

- The user asks for DDD, Clean Architecture, aggregates, bounded contexts, or ubiquitous language.
- The feature has non-trivial business rules, lifecycle constraints, policies, workflows, or consistency boundaries.
- Multiple teams or subsystems use similar words with different meanings.
- The task involves integration between internal domain logic and external APIs or legacy systems.

Do not use DDD by default for:
- thin wrappers over external APIs
- simple admin CRUD
- format conversion tasks
- one-off scripts with little business logic

## Working Model

Start by writing five things before implementation:

1. Domain goal: what business capability is being implemented.
2. Ubiquitous language: core terms and their exact meanings.
3. Bounded contexts: where terminology or rules change.
4. Invariants: what must always remain true.
5. Integration edges: where anti-corruption or translation is needed.

If you cannot name the invariants or context boundaries, do not pretend the design is DDD yet.

## Workflow

1. Decide whether DDD is justified.
Use DDD only if domain complexity is real. If the task is mostly CRUD, use simpler architecture.

2. Model the domain language.
Normalize business terminology first. Prefer domain terms over database or transport terms.

3. Define bounded contexts.
Separate contexts when the same term has different meanings, different rules, or different owners.

4. Identify aggregates.
Use aggregates to enforce transactional consistency and invariants. Keep them small.

5. Distinguish entity, value object, and service roles.
- Entities have identity and lifecycle.
- Value objects are defined by attributes and should usually be immutable.
- Domain services hold domain operations that do not naturally belong to one entity or value object.

6. Isolate application orchestration from domain logic.
Application services coordinate use cases, repositories, side effects, and external calls. Domain logic stays in the domain model.

7. Use domain events deliberately.
Emit domain events for important business facts, especially when side effects cross aggregate or context boundaries.

8. Add anti-corruption layers at external boundaries.
Translate external contracts into domain language instead of leaking provider schemas into the core model.

## Hard Rules

- Do not create repositories, factories, events, and aggregates unless they have a clear job.
- Do not let ORM models define the domain language.
- Do not push business rules into controllers, handlers, or UI components.
- Do not make aggregates wider than the consistency boundary requires.
- Do not use anemic models for genuinely complex domain behavior.
- Do not force DDD vocabulary into a task that does not need it.

## Litmus Checks

- Can the core domain be explained without mentioning framework classes?
- Are invariants enforced in the domain layer, not only in handlers or tests?
- Does each bounded context own its own language and rules?
- Are external provider DTOs translated before reaching core domain code?
- Would removing the ORM leave the core model mostly intact?

## Output Expectations

When using this skill, prefer output that explicitly includes:
- domain glossary
- bounded context map
- aggregate and invariant list
- application service flow
- anti-corruption decisions
- reasons for not using DDD in parts that do not need it

## References

Read [ddd-best-practices.md](./references/ddd-best-practices.md) when you need the detailed heuristics, anti-patterns, and source-backed rationale behind these rules.
