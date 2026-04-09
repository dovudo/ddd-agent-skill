# DDD Best Practices

This reference keeps the source-backed heuristics out of the main `SKILL.md`.

## Source Frame

The guidance in this skill is based mainly on:
- Martin Fowler on ubiquitous language, bounded contexts, domain events, and the anemic domain model.
- Microsoft architecture guidance for DDD in microservices and complex business domains.

Useful source URLs:
- https://martinfowler.com/bliki/UbiquitousLanguage.html
- https://martinfowler.com/bliki/BoundedContext.html
- https://martinfowler.com/bliki/DomainEvent.html
- https://martinfowler.com/bliki/AnemicDomainModel.html
- https://learn.microsoft.com/azure/architecture/microservices/model/domain-analysis
- https://learn.microsoft.com/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice

Use those sources as the baseline model:
- DDD is for complex domains, not for every codebase.
- Strategic design comes before tactical patterns.
- Consistency boundaries matter more than class taxonomy.

## Strategic Design First

Before tactical design, answer:
- What is the business capability?
- Which subdomains are core, supporting, or generic?
- Where do language and rules diverge enough to justify bounded contexts?

Practical rule:
- If two parts of the system share a database table but not the same meaning, they probably need separate bounded contexts.
- If one team says "customer" and another means something materially different by "customer", do not force one model across both.

## Ubiquitous Language

Ubiquitous language is not just naming style. It is the shared vocabulary between code, conversations, documents, and tests.

Apply it like this:
- Name aggregates, value objects, domain events, commands, and policies with business terms.
- Prefer domain names over transport names such as `Request`, `Response`, `Payload`, or `Record` inside the core domain.
- Keep a short glossary for terms that are easy to confuse.

Red flag:
- If engineers, PMs, and code use three different names for the same concept, the model is probably blurry.

## Bounded Contexts

Use bounded contexts when:
- a term changes meaning across parts of the system
- policies differ
- lifecycle and ownership differ
- integrations become translation-heavy

Do not split contexts just because there are multiple services.

Good boundary signal:
- crossing the boundary requires translation, mapping, or policy reinterpretation

Bad boundary signal:
- splitting purely by folder, framework layer, or team fashion

## Aggregates

Use aggregates to protect invariants inside a transactional consistency boundary.

Good practice:
- Keep aggregates small.
- One aggregate should guard one consistency boundary.
- Reference other aggregates by identity when possible, not by direct object graph.

Red flags:
- giant aggregates with many child collections
- aggregates used as general object trees
- modifying multiple aggregates in one transaction because the boundary was never defined

Question to ask:
- what business rule breaks if this aggregate is partially updated?

That answer usually defines the aggregate boundary.

## Entities and Value Objects

Entities:
- have identity
- change over time
- participate in lifecycle

Value objects:
- are defined by attributes, not identity
- are often immutable
- should encapsulate validation and formatting when those belong to the concept

Red flag:
- value objects represented as primitive strings everywhere, with validation spread across handlers

## Domain Services vs Application Services

Use a domain service when:
- the operation is domain logic
- it does not naturally belong to one entity or value object

Use an application service when:
- the logic is orchestration
- it loads aggregates, calls repositories, publishes events, and coordinates external systems

Red flag:
- application services containing all the business rules while domain objects are passive data bags

That is close to Fowler's anemic domain model anti-pattern for complex business domains.

## Domain Events

Use domain events for important business facts, not for every setter.

Good use:
- `OrderPlaced`
- `CreditReserved`
- `PolicyCancelled`

Bad use:
- `NameChanged` for every trivial field mutation without domain significance

Domain events are especially useful when:
- side effects cross aggregate boundaries
- different bounded contexts react to the same business fact
- the core model should stay decoupled from downstream actions

## Anti-Corruption Layers

Use anti-corruption layers when integrating with:
- legacy systems
- third-party APIs
- internal systems with incompatible models

Rule:
- external models should terminate at the boundary
- translate them into domain language before they touch the core model

Red flag:
- provider DTOs, raw webhook payloads, or ORM-specific types leaking into domain entities

## When Not To Use Full DDD

Do not force full DDD when:
- the domain is simple and stable
- most logic is validation plus CRUD
- the main complexity is infrastructure, not business policy
- the team cannot maintain the model discipline

In such cases:
- keep a clean modular architecture
- still use good naming and invariants
- skip bounded context theater and unnecessary pattern scaffolding

## Practical Deliverables

For substantial DDD tasks, produce:
- a glossary of key domain terms
- a bounded context map
- aggregate definitions with invariants
- a list of domain events
- a list of anti-corruption boundaries
- a note on what is intentionally not modeled with DDD

## Useful Anti-Patterns To Watch

- Anemic domain model in a complex domain
- Entity explosion without clear invariants
- Repository per table instead of per aggregate root
- Framework-first naming inside the domain
- Shared "common" model across contexts with different meanings
- Declaring DDD while keeping all logic in controllers, handlers, or services

## Agentic Coding Implications

These heuristics become more important when an AI coding agent is doing the work:

- Short, explicit architecture context beats generic "think architecturally" instructions.
- Agents perform better when the domain brief is written before coding starts.
- One bounded context per change is safer than free-form edits across the whole repo.
- Contracts between contexts should be stated explicitly before code changes cross them.
- Too much always-on instruction text reduces compliance and increases noise.

In practice, this means the skill should bias toward:
- a short glossary
- a small context map
- explicit invariants
- narrow implementation scope
- review for cross-context leakage

## Public Discussion Signals

The public signal for "DDD for agents" is still thin, but adjacent agentic coding discussion is useful:

- Teams report better outcomes when architecture, coding, and debugging are treated as separate stages.
- Long-running agent projects benefit from pairing tests with architecture context and expected behavior.
- Lightweight architecture artifacts such as `AGENTS.md`, dependency maps, and ownership notes are often enough to produce most of the value.
- Overloaded global instruction files can hurt more than help because they bloat every agent context window.

Those patterns support a pragmatic conclusion:

For AI agents, DDD is most valuable as a way to make boundaries and language explicit, not as a mandate to maximize pattern usage.
