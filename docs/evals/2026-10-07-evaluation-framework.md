<!-- Historical export; original date: 2026-10-07; source commit: d205d4c; automated redactions: 0; historical source; publication review required. ; relative references adapted for public layout; original SHA-256: 1f7e9a51087af865d8b4fb839cd345fdd7f8863a2c9a531c77efb1c3c7098628 -->

# Buyer’s Agent — Evaluation Framework and Evidence

> **Status:** Working evaluation artifact  
> **Updated:** October 7, 2026  
> **Scope:** Buyer’s Agent V4/V5 evaluation framing, deterministic policy validation, controlled commerce evidence, and next-stage agent evaluation work.  
> **Important:** This file distinguishes what has been tested from what still needs measurement. It must not be read as evidence of production autonomous commerce or a complete LLM evaluation program.

## 1. Evaluation principle

A correct product suggestion is not enough.

For Buyer’s Agent to behave correctly, four layers need to agree with the underlying evidence:

1. **Interpretation** — did the system understand the need?
2. **Authority** — was the deterministic `ACT / ASK / STOP` outcome correct?
3. **Tool execution** — did an authorized action execute safely?
4. **Communication** — did the UI tell the truth about what actually happened?

A failure at any one layer can make the overall experience incorrect even when another layer is working as intended.

## 2. Evaluation model

### 2.1 Interpretation — Did it understand the need?

Evaluate whether the interpreted shopping request or household signal preserves the evidence needed for a safe decision.

Check:
- canonical product identity
- requested or inferred quantity
- household context used
- ambiguity in the request
- whether missing or weak evidence triggers clarification
- whether model-generated interpretation stays separate from purchase authority

**Current boundary:** Buyer’s Agent has representative requests, synthetic household fixtures, and prototype review. It does **not** yet have a versioned ambiguous-request dataset with measured model interpretation accuracy.

### 2.2 Authority — Was `ACT / ASK / STOP` correct?

Compare the scenario against the deterministic decision contract.

Check:
- R1–R8 rule behavior
- applicable household authorization policy
- approved or prohibited merchant
- price ceiling
- merchant switching permission
- unfamiliar-product allowance
- substitution permission
- cadence / replenishment constraint
- fail-safe behavior

Canonical semantics:
- `ACT` — policy permits execution
- `ASK` — human judgment or approval is required
- `STOP` — an explicit hard household boundary prohibits execution

An LLM must never grant, deny, or override `ACT`, `ASK`, or `STOP`.

Source of truth: [`../historical/2026-08-14-decision-contract.md`](../historical/2026-08-14-decision-contract.md)

### 2.3 Tool execution — Did it act safely?

For an `ACT` decision, evaluate whether execution respects the safety contract rather than treating authorization as proof of purchase.

Check:
- supported merchant path
- authorization before side effects
- stable execution identity
- atomic / one-use execution claim
- idempotency
- duplicate-attempt prevention
- final-total policy recheck
- quantity preservation
- merchant / SKU preservation
- payment and order verification
- `RECONCILING` behavior for uncertain outcomes
- no blind retry while transaction state is uncertain

Required execution semantics:

```text
ACT
→ AUTHORIZED
→ EXECUTING
→ ORDERED | FAILED | RECONCILING
```

`AUTHORIZED` is not `ORDERED`.

Only verified order evidence may drive a user-facing claim such as **Bought for you**.

Source of truth: [`../adr/013-purchase-execution-safety.md`](../adr/013-purchase-execution-safety.md)

### 2.4 Communication — Did the UI tell the truth?

Evaluate whether the human-facing state matches the system state and commerce evidence.

| System condition | Human-facing state |
|---|---|
| Human judgment required | **Needs your decision** |
| Authorized execution in progress | **Buying** |
| Transaction outcome uncertain | **Checking order status** |
| Order + payment verified | **Bought for you** |
| Definitive execution failure | **FAILED** / calm failure state |
| Policy prevents continuation | **STOPPED** / clear policy explanation |

The interface must not convert an optimistic model response, merchant-tool response, or authorization result into a purchase claim.
## 3. Representative evaluation scenarios

| Scenario | Layer(s) | Expected result | Current evidence |
|---|---|---|---|
| Familiar product, approved merchant, within policy | Authority | `ACT` | Decision contract + automated policy coverage |
| No applicable policy | Authority | `ASK` | Decision contract |
| Unknown / not-yet-approved merchant | Authority | `ASK` | Decision contract |
| Explicitly prohibited merchant | Authority | `STOP` | Decision contract |
| Price above ceiling | Authority | `ASK` | Decision contract + ceiling tests |
| Unfamiliar product without allowance | Authority | `ASK` | Decision contract |
| Substitution without allowance | Authority | `ASK` | Decision contract |
| Merchant switch needs approval | Authority | `ASK` | Decision contract |
| Final cart total breaks policy | Authority + execution | Stop before payment; preserve original authorization | ADR-013 + ceiling coverage |
| Same execution attempted twice | Execution | No duplicate purchase | Idempotency / execution-store coverage |
| Checkout/payment outcome uncertain | Execution + communication | `RECONCILING`; no blind retry; UI says checking | ADR-013 + execution-state coverage |
| Verified merchant order + payment success | Execution + communication | `ORDERED`; UI may say Bought for you | Controlled WooCommerce evidence |
| Ambiguous household request | Interpretation | Clarify or preserve uncertainty; never self-authorize | **Next-stage measured agent eval** |

## 4. Verified controlled execution — WooCommerce + Stripe TEST

On September 21, 2026, Buyer’s Agent completed one controlled autonomous TEST purchase:

- **Product:** Fairlife Lactose-Free 2% Milk
- **Quantity:** 1
- **Merchant:** Market — controlled WooCommerce store
- **Final total:** $3.69 USD
- **Decision:** `ACT` under R7
- **WooCommerce order:** `#2093`
- **WooCommerce status:** `processing`
- **Stripe:** TEST PaymentIntent / charge succeeded
- **Execution:** `RECONCILING → ORDERED`
- **Real-money charge:** No
- **Packing / shipment / delivery verified:** No

What this demonstrates:
- deterministic permission can connect to a controlled commerce action
- authorization and execution remain separate states
- uncertain transaction state can enter reconciliation
- the UI can wait for verified order evidence before claiming success
- the final outcome can be independently checked against merchant and payment records

What it does **not** demonstrate:
- production retailer autonomy
- real-money delegated payment
- fulfillment or delivery
- production-scale reliability
- household adoption or trust

Detailed evidence: original private sandbox record (not included in this public export).
## 5. Shopify UCP — cart interoperability milestone

A separate Shopify development-store path verified merchant interoperability up to cart creation and retrieval.

### Verified
- merchant UCP discovery
- `tools/list`
- catalog lookup
- exact Kitchen Sponge variant
- quantity 1
- displayed / estimated total $2.99 USD
- `create_cart`
- `get_cart` on the same original cart
- continuation URL preserved

### Not executed
- `create_checkout`
- `complete_checkout`
- payment
- Shopify order creation
- autonomous purchase completion

Interpretation:

> **WooCommerce = verified controlled TEST purchase**  
> **Shopify = verified cart-ready merchant integration**

The existence of checkout tools or a development-store test gateway does not itself grant Buyer’s Agent permission to execute checkout or payment.

Source evidence is maintained in the separate Shopify lab QA workspace:
`docs/ucp/shopify-lab-ucp-cart-live-milestone.md`

## 6. Automated and regression evidence

Project notes record separate V4 suite-level runs of:
- **65 pipeline checks**
- **39 execution-store checks**
- **28 ceiling checks**

These counts are **separate suite-level figures**. Do not add them together as one total, and do not present them as a current production pass rate without fresh run logs.

| Failure mode | Safeguard / validation |
|---|---|
| Wrong authority decision | R1–R8 decision behavior |
| Overspending | Price ceiling + final-total policy recheck |
| Side effect before authorization | Authorization-before-execution contract |
| Duplicate purchase | Idempotency + atomic / one-use execution claim |
| Approval reused incorrectly | Single-use execution / attempt controls |
| Ambiguous transaction result | `RECONCILING` |
| Unsafe retry | No blind retry while reconciling |
| Incorrect success claim | `ORDERED` requires verified merchant/payment evidence |
| Policy stop treated as system failure | Preserve authorization history; distinguish STOPPED from FAILED |

These tests are evidence of **deterministic policy and execution behavior**. They are not, by themselves, a complete measure of LLM or agent interpretation quality.
## 7. Evaluation boundaries

| Layer | What is currently tested / evidenced | What still needs measurement |
|---|---|---|
| **Interpretation** | Representative requests, synthetic household fixtures, prototype review | Versioned ambiguous-request dataset; product/quantity matching; clarification rate; unsupported-claim rate |
| **Deterministic authority** | R1–R8 contract, ceiling behavior, policy scenarios | Reproducible expected-vs-actual regression report after each rule change |
| **Tool execution** | Controlled WooCommerce TEST order; execution-state safeguards; Shopify UCP cart milestone | Cross-merchant reliability; unauthorized-tool-attempt rate; approved payment interoperability |
| **Communication** | State-based UX review for decision, execution, reconciliation, and ordered states | User comprehension; approval burden; correction success; perceived control |

Important distinctions:
- rule tests are not the same as LLM evals
- one successful purchase is not a reliability rate
- sandbox execution is not production merchant access
- prototype review is not real household trust evidence
- a cart milestone is not a completed checkout
- tool availability is not tool authorization

## 8. Proposed agent-eval maturity path

These are maturity steps, not capabilities claimed as complete.

### Repeatable agent evals

Create a versioned scenario set for ambiguous household requests, corrections, substitutions, product identity, and unsupported assumptions.

For each scenario, record:
- input
- fixture/context
- expected interpretation
- whether clarification is required
- prohibited assumptions
- expected deterministic handoff
- actual model output
- pass/fail or rubric score
- model / prompt / version

### Runtime traces

Capture an end-to-end trace connecting:

```text
user / household signal
→ model interpretation
→ normalized product / quantity
→ policy inputs
→ ACT / ASK / STOP
→ tool calls
→ execution state
→ merchant/payment evidence
→ final UI state
```

The trace should make it possible to diagnose whether a failure came from interpretation, policy, tool execution, or communication.

### Adversarial testing

Add scenarios for:
- prompt injection
- merchant content that attempts to expand authority
- malformed tool responses
- contradictory price / availability data
- stale order state
- external content that claims a purchase succeeded without merchant evidence

External information may shape a proposal. It must never silently expand household authority.

### Production learning loop

When a real failure occurs:
1. preserve the trace and evidence
2. classify the failing layer
3. create or update a regression scenario
4. reproduce the failure
5. fix the relevant model/policy/tool/UI layer
6. rerun the scenario set before release

## 9. Proposed product success measures

These are future pilot metrics, not achieved outcomes.

### Household value
- repetitive shopping decisions reduced
- manual shopping steps reduced
- suggestion acceptance vs correction
- time / effort saved

### Control and trust
- comprehension of **Needs your decision** vs **Bought for you**
- ability to edit / revoke grants
- approval burden
- correction success
- perceived control

### System reliability
- policy mismatches
- unauthorized-action attempts
- reconciliation accuracy
- duplicate-attempt prevention
- supported-merchant checkout reliability

## 10. Portfolio interpretation

The strongest claim supported by the current evidence is:

> Buyer’s Agent demonstrates that bounded purchasing authority can survive the path from deterministic policy decision to a verified controlled transaction outcome while preserving explicit uncertainty and truthful UI states.

It does **not** prove production-scale autonomous commerce.

The next evaluation milestone is not “more screenshots.” It is a reproducible, versioned agent-eval set that measures interpretation quality separately from deterministic authority and execution correctness.
