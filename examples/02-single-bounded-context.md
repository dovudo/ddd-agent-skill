# Example: Single Bounded Context

## Task

Implement subscription pause and resume rules.

## DDD Fit

Yes. This is a single bounded context with meaningful lifecycle rules.

## Domain Brief

- Domain goal: manage subscription lifecycle state safely
- Context: Billing
- Core terms: Subscription, Pause Window, Resume Date, Billing Cycle
- Invariant: a paused subscription must not generate invoices during the pause window
- Invariant: resume date cannot precede pause date

## Implementation Shape

- Aggregate root: `Subscription`
- Value objects: `PauseWindow`, `BillingCycle`
- Domain events: `SubscriptionPaused`, `SubscriptionResumed`
- Application service: orchestrates repositories, persistence, and notifications

## Why This Works For Agents

- One context only
- Clear invariants
- Explicit state machine
- No cross-context translation yet
