<!-- Historical export; original date: 2026-08-25; source commit: 6dd474e; automated redactions: 0; historical source; publication review required. ; original SHA-256: bb2d99c885a26b47cba54093e8741230aad6712382a9efc55aeae4b296d6a154 -->

# ADR-013 — Purchase Execution Safety and Idempotency

**Decision status:** Accepted  
**Implementation status:** ARCHITECTURE DEFINED — NOT YET IMPLEMENTED IN PRODUCTION PIPELINE

---

## Context

A sandbox-only Purchase Executor was proven on `feature/market-commerce-integration`. It demonstrated that the Buyer Agent can complete an end-to-end WooCommerce + Stripe TEST purchase within deterministic household policy:

- canonical product: CP-FRESH-001
- merchant: Market (controlled WooCommerce sandbox)
- final total: $0.69 USD
- WooCommerce order: 2088
- Stripe TEST payment: success
- executionState: ORDERED

The isolated executor is functionally correct in the happy path but is not production-grade. It does not prevent duplicate purchases under concurrent requests, serverless cold-start restarts, or client retries. It does not persist execution state before making external calls. It does not define a structured approach to ambiguous checkout/payment outcomes.

V4 must address these gaps before the executor is wired into the production pipeline.

---

## Decision

### 1. Durable execution identity

Every executable PURCHASE decision that resolves to ACT receives a stable `executionId` (UUID) generated at authorization time.

The `executionId` is:
- generated once, at the moment the ACT decision is made
- returned to the caller with the authorization result
- supplied back to the executor when execution is invoked
- the idempotency anchor for all downstream operations

### 2. Atomic execution claim

Before any external purchase side effect, the backend must atomically claim the execution in Supabase.

Claim semantics:
- if no record exists for this `executionId` → write EXECUTING and continue
- if a record already exists for this `executionId` → return the existing execution result without performing a new purchase

Concurrent or repeated attempts using the same `executionId` must not create a second purchase. This prevents duplicate orders from:
- concurrent API requests (e.g., mobile retry + background job)
- serverless cold-start restarts
- client-side retries after timeout

### 3. Required execution lifecycle

```text
AUTHORIZED
      ↓
[atomic claim: write EXECUTING to Supabase — before first external purchase side effect]
      ↓
Read-only product/merchant lookups (do not require a new claim)
      ↓
External purchase side effects (WooCommerce cart + Stripe payment)
      ↓
ORDERED         — WooCommerce order and payment success verified
  or FAILED     — definitive failure; evidence confirms no successful purchase occurred
  or RECONCILING — outcome uncertain; do not retry until resolved
```

- **ASK and STOP must never create an execution claim.** Policy enforcement happens before any external call.
- **AUTHORIZED does not mean ORDERED.** The UI must not claim "Bought for you" until ORDERED is confirmed.
- **FAILED must not rewrite the ACT authorization.** Authorization and execution are independent.
- **RECONCILING is not FAILED.** Do not communicate purchase failure to the user until the outcome is confirmed.

### 4. Execution persistence

Persist the following evidence to support audit and reconciliation:

| Field | When populated |
|---|---|
| `executionId` | Always — idempotency anchor |
| `householdId` | Always |
| `decisionRef` | Always — reference to the decision_log entry |
| `canonicalProductId` | Always |
| `merchantName` | Always |
| `merchantSku` | Always |
| `authority` | Always — `ACT` (the authorization that permitted execution) |
| `executionState` | Always — `EXECUTING` → `ORDERED` / `FAILED` / `RECONCILING` |
| `finalTotal` | When cart totals are read |
| `currency` | When cart totals are read |
| `wooOrderId` | When ORDERED, or when known during RECONCILING |
| `wooOrderStatus` | When ORDERED |
| `stripeIntentRef` | When ORDERED and available, or when known during RECONCILING — `pi_*` only, not a credential |
| `failureReason` | When FAILED — sanitized, no credentials |
| `reconciledAt` | When RECONCILING resolves — timestamp of last reconciliation attempt |
| `reconciledNote` | When RECONCILING — sanitized description of reconciliation evidence and outcome |
| `createdAt` | Always |
| `updatedAt` | Always — updated on every state transition |

### 5. Final-total policy recheck

Before any payment attempt, the executor must recheck the household policy against the **final cart total** including item price, shipping, and tax.

If the final total causes the recheck to return ASK or STOP:
- execution must stop immediately
- no Stripe Confirmation Token must be created
- no payment must be attempted
- no WooCommerce order must be created
- the execution claim is released / written as policy-stopped (not FAILED)
- the original ACT authorization decision is preserved and unchanged

This is not an execution failure. It is a correct policy enforcement action.

### 6. RECONCILING — uncertain checkout / payment outcomes

When the purchase outcome is uncertain, write `RECONCILING`. Do not retry.

Use RECONCILING when:
- the checkout or payment request may have reached WooCommerce or Stripe but no confirmed response was received
- the request timed out after submission
- the network connection was lost after submission
- the merchant or payment response is incomplete or contradictory
- the Buyer Agent cannot prove either successful order or definitive failure

Required behavior once RECONCILING:
1. Keep the same `executionId` — it remains the idempotency anchor.
2. Write `RECONCILING` with available evidence (WooCommerce order ID if known, Stripe PaymentIntent reference if known).
3. Inspect WooCommerce: query for an order matching this session's Cart-Token or order ID.
4. Inspect Stripe: query for a PaymentIntent matching the known reference.
5. If success is verified → transition to `ORDERED`.
6. If failure/no-purchase is verified → transition to `FAILED`.
7. If evidence is still insufficient → remain `RECONCILING` and schedule another inspection.

The user-facing UI must not communicate purchase failure while RECONCILING. Suggested language: "Checking order status…" or "We're confirming whether the purchase went through."

Only ORDERED may display "Bought for you."

Blind retry without reconciliation risks duplicate charges.

### 7. Stripe credential scope

Stripe secret keys must remain server-side only. They must never be:
- sent to the mobile client
- logged in any form
- included in error messages or failure reasons

The Stripe Confirmation Token (`ctoken_*`) is ephemeral and must not be logged, stored, or referenced after it is serialized into the checkout request body.

The Stripe PaymentIntent ID (`pi_*`) is a non-sensitive reference identifier and may be stored and displayed for audit purposes.

### 8. Current isolated executor status

The executor on `feature/market-commerce-integration` (`artifacts/api-server/src/lib/purchaseExecutor.ts`) is **not production-grade** because:

- it does not write an atomic execution claim to Supabase before making external calls
- it does not prevent duplicate purchases under concurrent requests or client retries
- it does not persist execution state or audit evidence
- it does not implement structured reconciliation for ambiguous outcomes

It is appropriate for the controlled sandbox proof. It must not be wired into the production API pipeline until items 1–4 in the V4 implementation order are complete.

---

## Alternatives Considered

### Fire-and-forget execution with no idempotency

Rejected: any timeout, retry, or concurrent call can produce a duplicate charge. Unacceptable for a system managing household money.

### Client-generated idempotency keys only

Rejected: client-generated keys can be omitted, reused incorrectly, or regenerated on retry. The server must own the canonical `executionId` and enforce uniqueness.

### Optimistic execution with post-hoc deduplication

Rejected: post-hoc deduplication is slower than pre-claim prevention and cannot undo a charge that has already cleared. Prevention is correct; detection is a backup.

### Separate execution microservice

Deferred: adds deployment complexity without providing correctness benefits that a well-designed Supabase atomic claim cannot. Revisit if the execution volume or reliability requirements grow beyond what a single-service claim can provide.

---

## Rationale

Agentic purchase execution differs from a typical API request: it involves real money, external merchant state, and a payment processor that may process a charge before the network confirms success to the caller.

The consequences of a bug in this layer are:
- a household charged twice for the same item
- a purchase that the household did not authorize
- an audit trail that does not match the actual order state

These risks justify a conservative approach: claim before acting, persist before confirming, reconcile before retrying.

---

## Consequences

- Before the first external purchase side effect, the backend must successfully perform one atomic claim changing the durable execution record from AUTHORIZED → EXECUTING. Read-only product and merchant lookups do not each require a new atomic claim.
- The execution claim must be fast and atomic. Use a unique constraint on `executionId` to let the database enforce uniqueness rather than relying on application-level locks.
- The same `executionId` remains the idempotency anchor throughout EXECUTING, RECONCILING, and the final transition to ORDERED or FAILED.
- EXECUTING and RECONCILING states must be queryable. If a serverless function restarts mid-execution, the system must detect the in-flight claim and enter RECONCILING rather than starting a new purchase attempt.
- The mobile UI must handle EXECUTING and RECONCILING as distinct real states. The user should not retry while either is active.
- Uncertain outcomes must enter RECONCILING and be surfaced honestly rather than silently retried or silently dropped.
