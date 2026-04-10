# Example: Cross-Context Change

## Task

When an order is paid, reserve inventory and trigger fulfillment.

## DDD Fit

Yes, but do not treat this as one giant model.

## Contexts

- Billing: payment confirmation and financial status
- Inventory: stock reservation rules
- Fulfillment: shipment creation and dispatch policy

## Key Rule

Do not freely edit all three contexts in one undifferentiated pass.

## Better Shape

- Payment confirmed in Billing emits a business fact
- Inventory reacts through a contract and reserves stock
- Fulfillment reacts only after inventory success

## Agent Guidance

- Document the context map first
- Name the contracts between contexts
- Keep each context's vocabulary local
- Review for boundary leaks before finishing
