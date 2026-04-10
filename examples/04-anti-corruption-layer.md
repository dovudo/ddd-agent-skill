# Example: Anti-Corruption Layer

## Task

Integrate a third-party CRM webhook into internal customer onboarding logic.

## DDD Fit

Yes, mostly because the external schema should not become the internal model.

## Boundary Decision

- External payload remains at the edge
- Translate CRM fields into internal onboarding language
- Reject provider-specific names in the core domain

## Good Shape

- Webhook handler parses transport payload
- ACL translator maps provider concepts into domain commands
- Domain model receives internal concepts only

## Bad Shape

- Passing raw webhook JSON into domain entities
- Naming core concepts after provider field names
- Making provider enums part of the internal model
