<!-- Historical export; original date: 2026-08-14; source commit: 722d20d; automated redactions: 0; historical source; publication review required. ; original SHA-256: 3d3a19fb53dd6a5b6d2d54981e672e63cc7d8bd4c8ed473d9ad75df77b3f7aea -->

# Buyer Agent Decision Contract

> **Version:** V3 Core
> **Status:** Approved baseline
> **Purpose:** Define the stable product and system contract that connects household intent, commerce data, deterministic authorization, API responses, UI states, and decision logging.

## 1. Core principle

The Buyer Agent separates **what is happening** from **what authority the agent has**.

These are two independent dimensions:

### Intent

- `PURCHASE` — the household intends to buy a product.
- `RECOMMEND` — the agent is surfacing an advisory; no purchase is being initiated.
- `MONITOR` — the agent is tracking a future need, cadence, or condition.

### Authority

Authority applies to `PURCHASE` intent only.

- `ACT` — the agent is authorized to proceed.
- `ASK` — human judgment or approval is required.
- `STOP` — a genuine hard household policy boundary prohibits execution.

`RECOMMEND` is not an authority state.

## 2. Non-negotiable invariants

1. An LLM must never produce or override `ACT`, `ASK`, or `STOP`.
2. Authorization is deterministic and comes from explicit household policy and runtime commerce context.
3. AI may interpret natural-language intent and may humanize a deterministic reason for display.
4. Unknown or not-yet-approved conditions default to `ASK`, not `STOP`.
5. `STOP` is reserved for explicit hard boundaries such as an explicitly prohibited merchant, blocked product/category, or household rule that forbids execution.
6. `ACT` means **authorized to execute**, not automatically **purchased**.
7. The UI may claim `Bought`, `Ordered`, or equivalent only after order execution succeeds and returns an order identifier.
8. If execution is unavailable or fails after `ACT`, the UI must use truthful language such as `Purchase authorized`, `Ready to order`, or `Couldn’t complete the order`.
9. Backend schema must not dictate user-facing policy language.
10. Canonical product identity uses the `CP-*` form from the canonical product attribute as the source of truth.

## 3. Evaluation request

```ts
type BuyerIntent = 'PURCHASE' | 'RECOMMEND' | 'MONITOR';

type DecisionRequest = {
  householdId: string;
  canonicalProductId: string; // CP-* form
  intent: BuyerIntent;
};
```

## 4. Runtime evidence

The evaluation pipeline may resolve the following evidence before authorization:

```ts
type MerchantOffer = {
  merchantId: string;
  merchantName: string;
  canonicalProductId: string;
  merchantSku: string;
  price: number;
  currency: string;
  inStock: boolean;
  purchasable: boolean;
};

type AuthorizationPolicy = {
  category: string;
  autonomyLevel: string;
  maxItemPrice?: number;
  substitutionsAllowed: boolean;
  unfamiliarProductsAllowed: boolean;
  merchantSwitchingAllowed: boolean;
  approvedMerchants: string[];
  prohibitedMerchants?: string[];
};

type DecisionEvidence = {
  offers: MerchantOffer[];
  selectedOffer?: MerchantOffer;
  preferredMerchant?: string;
  isFamiliar: boolean;
  isSubstitution: boolean;
  policy?: AuthorizationPolicy;
};
```

The exact persistence schema may differ. This contract defines the normalized decision inputs, not the database layout.

## 5. Decision result

```ts
type Authority = 'ACT' | 'ASK' | 'STOP';

type DecisionResult = {
  intent: BuyerIntent;
  authority?: Authority; // required for PURCHASE; omitted for pure RECOMMEND/MONITOR outputs
  ruleFired?: string;
  reasonCode?: string;
  reason: string;
  selectedMerchant?: string;
  selectedPrice?: number;
  savingsVsAlternative?: number;
  requiresUserAction: boolean;
  executionState?: 'NOT_APPLICABLE' | 'AUTHORIZED' | 'ORDERED' | 'FAILED';
  orderId?: string;
};
```

## 6. Intent behavior

### PURCHASE

Runs the deterministic authorization path and returns `ACT`, `ASK`, or `STOP`.

### RECOMMEND

Returns advisory information only. It must not silently create purchase authority or imply that an order is pending.

### MONITOR

Represents a tracked future condition or replenishment state. It is not a purchase authorization outcome.

## 7. Authority semantics

### ACT

Use when the purchase is familiar/allowed and every applicable policy boundary is satisfied.

Examples:
- approved merchant
- within price ceiling
- familiar product where required
- merchant switch permitted where applicable
- substitution permitted where applicable

### ASK

Use when user judgment is required or policy is incomplete/uncertain.

Examples:
- no applicable policy found
- unknown or not-yet-approved merchant
- price above ceiling
- unfamiliar product when explicit allowance is absent
- merchant switch requires approval
- substitution requires approval
- fail-safe escalation

### STOP

Use only for explicit hard prohibitions.

Examples:
- explicitly prohibited merchant
- explicitly blocked category/product type
- household rule that forbids purchase execution

`STOP` must be rare and must not be used as a generic uncertainty state.

## 8. R1–R8 verification mapping

The current Python engine must be validated against this contract before V3 implementation is accepted.

| Rule | Expected V3 interpretation |
|---|---|
| R1 — policy must exist | No policy → `ASK` |
| R2 — merchant policy | Unknown/not-yet-approved merchant → `ASK`; explicitly prohibited merchant → `STOP` |
| R3 — merchant switching | Switch not allowed without approval → `ASK` |
| R4 — price ceiling | Price above ceiling → `ASK` |
| R5 — unfamiliar product | Not explicitly allowed → `ASK` |
| R6 — substitution | Not explicitly allowed → `ASK` |
| R7 — autonomy level | Must resolve consistently to `ACT`, `ASK`, or a genuine hard `STOP`; advisory/recommendation is not an authority state |
| R8 — fail-safe | Unresolved/unsafe-to-decide condition → `ASK` |

If the existing Python implementation disagrees with this mapping, the contract wins and the implementation must be adapted explicitly rather than silently preserving incompatible semantics.

## 9. Commerce selection rules

1. Merchant offers must be normalized by canonical product ID.
2. Out-of-stock or non-purchasable offers must not be selected.
3. Cheapest price alone does not determine authorization.
4. Merchant preference, merchant-switching permission, familiarity, substitution, and price policy must all remain available as decision evidence.
5. The decision engine authorizes the selected candidate; the LLM does not select authority.

## 10. API contract

V3 Core should expose a decision endpoint equivalent to:

```http
POST /api/decision/evaluate
```

Request:

```json
{
  "householdId": "...",
  "canonicalProductId": "CP-EGGS-001",
  "intent": "PURCHASE"
}
```

Response follows `DecisionResult`.

If ACT execution is supported, order execution may be a separate endpoint or an explicit execution step after authorization. The API must preserve the distinction between **authorized** and **ordered**.

## 11. UI transformation contract

The UI maps system semantics into human language; it must not expose raw engine/database terminology unnecessarily.

- `ACT + ORDERED` → may show `Ordered from FreshMart` / `Bought for you`.
- `ACT + AUTHORIZED` → show `Purchase authorized` / `Ready to order`.
- `ASK` → show a neutral decision card explaining what needs judgment.
- `STOP` → show calm explanatory copy such as `I didn’t purchase this because…`.
- `RECOMMEND` → show a distinct advisory card; do not imply purchase approval is being requested.
- `MONITOR` → show future/coming-up status; do not treat it as a purchase decision.

The Agent/Policy UI must translate persistence fields into household language, for example:

- `merchant_switching_allowed = true` → `You may switch stores when it saves money.`
- `max_item_price = 6` → `Buy automatically up to $6.`
- `substitutions_allowed = false` → `Ask before substituting.`

## 12. Decision logging

Every evaluated `PURCHASE` intent should be auditable. At minimum log:

- household ID
- canonical product ID
- selected merchant/offer
- intent
- authority
- rule fired / reason code
- human-readable reason source
- execution state
- order ID when present
- timestamp

AI-generated explanation text must never replace the deterministic reason/rule in the audit record.

## 13. Minimum V3 acceptance scenarios

V3 Core is not complete until these are demonstrated end-to-end:

1. **ACT** — familiar product, approved merchant, within policy.
2. **ASK** — judgment required, such as price ceiling, merchant switch, or unfamiliar product.
3. **RECOMMEND** — advisory output with no purchase authorization implied.
4. **STOP** — optional demo path, but if shown it must represent a genuine hard prohibition.

At least one scenario must use real FreshMart/ValueGrocer offer data, real policy evidence, deterministic evaluation, and decision logging.

## 14. Implementation-language boundary

This contract is intentionally language-neutral.

The V3 implementation may:
- keep the Python decision/commerce logic behind a service boundary, or
- port it to TypeScript inside the existing Express server.

That choice must be based on deployment simplicity, testability, and behavioral fidelity. The contract and verification scenarios are the acceptance criteria either way.
