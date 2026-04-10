# Example: DDD Is Overkill

## Task

Build an admin page to list users, filter by email, and toggle a `suspended` flag.

## Decision

Do not use full DDD.

## Why

- Domain complexity is low.
- The rules are simple validation and CRUD.
- There is no meaningful bounded context tension.
- Aggregates, domain events, and anti-corruption layers would add noise.

## Better Approach

- Use clear naming.
- Keep validation near the application layer.
- Add tests for filtering and state changes.
- Avoid ceremonial repositories and domain services.
