<!-- Historical export; original date: 2026-08-14; source commit: 8e3c783; automated redactions: 0; historical source; publication review required. ; original SHA-256: 71ed197ed25326970406e2f4d5175ca509748a766ed0b0dd6b3e3edcd2f6eb91 -->

# Decision Contract Verification — R1–R8

> **Date:** 2026-08-14
> **Branch:** V3
> **Source engine:** `buyers-agent/commerce-adapter/decision_engine.py`
> **Contract:** `docs/contracts/DECISION-CONTRACT.md`
> **Status:** Verification complete — implementation changes required before V3 acceptance

---

## Summary

The engine contains sound deterministic logic. Four rules match the contract directly (R3, R4, R5, R6). Four rules require change or resolution before V3 acceptance (R1, R2, R7, R8).

R1 and R8 both return `"ESCALATE"`, which is not a V3 authority name; both should resolve to `ASK`. R7's `"recommend"` autonomy level returns `"BLOCK"`, which collides with the contract's reserved `RECOMMEND` vocabulary and is not a valid V3 authority value; it should return `ASK`. R2's current behavior — not-in-approved-list → `ASK` — is correct for the unknown/not-yet-approved case and does not need to change for V3 Core. The `STOP` path for an explicitly prohibited merchant is valid only if an explicit prohibition signal exists in the actual persistence model. That field must be confirmed before any `STOP` implementation in R2 is attempted. `STOP` must not be manufactured to demonstrate the state; it is valid only when supported by explicit policy evidence.

---

## Verification Matrix

### R1 — Authorization policy must exist

| Field | Detail |
|---|---|
| **Engine code** | `if not policy: return { "decision": "ESCALATE", "rule": "R1", "reason": "No authorization policy exists for this category." }` |
| **Current V2 behavior** | Returns `ESCALATE` when no policy row is found for the household + category. |
| **Required V3 behavior** | No policy → `ASK`. `ESCALATE` is not a V3 authority name. (Contract §7, invariant 4: unknown/not-yet-approved conditions default to `ASK`.) |
| **Verdict** | **CONFLICT** |
| **Required change** | Change output `"decision"` from `"ESCALATE"` to `"ASK"`. Reason text is acceptable as-is. |

---

### R2 — Merchant authorization

| Field | Detail |
|---|---|
| **Engine code** | `approved_merchants = policy.get("approved_merchants") or []` / `if candidate["merchant"] not in approved_merchants: return { "decision": "ASK", "rule": "R2", ... }` |
| **Current V2 behavior** | Returns `ASK` for any merchant not in the `approved_merchants` list, regardless of why the merchant is absent. The engine has no concept of an explicit prohibition list. |
| **Required V3 behavior** | Two distinct cases per contract §7: <br>• Unknown / not-yet-approved merchant → `ASK` <br>• Explicitly prohibited merchant → `STOP` <br><br>The current engine behavior (not-in-approved-list → `ASK`) correctly handles the unknown/not-yet-approved case and matches the contract for that path. `STOP` is the correct outcome only when an explicit prohibition signal exists in the actual persistence model. Whether such a field exists in the live Supabase `authorization_policies` table must be confirmed before any `STOP` branch can be added to R2. If no explicit prohibition model exists in V3 Core, the current behavior — approved merchant continues; any other merchant → `ASK` — is correct and complete. |
| **Verdict** | **AMBIGUOUS** |
| **Required change** | Confirm whether the live Supabase schema includes an explicit merchant prohibition field (e.g. `prohibited_merchants`). If it does: add a check before the `approved_merchants` check; prohibited → `STOP`, not-in-approved-list → `ASK` as today. If it does not: no engine change is required for R2 in V3 Core. Do not add a `STOP` branch speculatively. `STOP` must not be manufactured to demonstrate the state; it is only valid when backed by explicit policy evidence. |

---

### R3 — Merchant switching

| Field | Detail |
|---|---|
| **Engine code** | `if preferred_merchant and candidate["merchant"] != preferred_merchant: if not policy.get("merchant_switching_allowed", False): return { "decision": "ASK", ... }` |
| **Current V2 behavior** | Returns `ASK` when the candidate merchant differs from the preferred merchant and `merchant_switching_allowed` is false. |
| **Required V3 behavior** | Same: merchant switch without permission → `ASK`. (Contract §7 ASK examples.) |
| **Verdict** | **MATCH** |
| **Required change** | None. |

---

### R4 — Price ceiling

| Field | Detail |
|---|---|
| **Engine code** | `if max_price is not None and candidate["price"] > float(max_price): return { "decision": "ASK", ... }` |
| **Current V2 behavior** | Returns `ASK` when the candidate price exceeds `max_item_price`. |
| **Required V3 behavior** | Price above ceiling → `ASK`. (Contract §7 ASK examples.) |
| **Verdict** | **MATCH** |
| **Required change** | None. |

---

### R5 — Unfamiliar product

| Field | Detail |
|---|---|
| **Engine code** | `if not familiar and not policy.get("unfamiliar_products_allowed", False): return { "decision": "ASK", ... }` |
| **Current V2 behavior** | Returns `ASK` when the product is unfamiliar and `unfamiliar_products_allowed` is false. |
| **Required V3 behavior** | Unfamiliar product without explicit allowance → `ASK`. (Contract §7 ASK examples.) |
| **Verdict** | **MATCH** |
| **Required change** | None. |

---

### R6 — Substitution

| Field | Detail |
|---|---|
| **Engine code** | `if is_substitution and not policy.get("substitutions_allowed", False): return { "decision": "ASK", ... }` |
| **Current V2 behavior** | Returns `ASK` when the candidate is a substitution and `substitutions_allowed` is false. |
| **Required V3 behavior** | Substitution without explicit allowance → `ASK`. (Contract §7 ASK examples.) |
| **Verdict** | **MATCH** |
| **Required change** | None. |

---

### R7 — Autonomy level

| Field | Detail |
|---|---|
| **Engine code** | Four branches keyed on `policy["autonomy_level"]`: `"recommend"` → `BLOCK`; `"prepare"` → `ASK`; `"ask"` → `ASK`; `"act"` → `ACT`. |
| **Current V2 behavior** | **Branch 1 — `"recommend"` autonomy:** returns `"BLOCK"` with reason `"Authority is limited to recommendations."` This name collides with the contract's `RECOMMEND` intent state, which is not an authority state at all. `BLOCK` is not a V3 authority value. **Branch 2 — `"prepare"` autonomy:** returns `ASK`. **Branch 3 — `"ask"` autonomy:** returns `ASK`. **Branch 4 — `"act"` autonomy:** returns `ACT`. |
| **Required V3 behavior** | Contract §7 and invariant from `CLAUDE.md`: R7 must resolve consistently to `ACT`, `ASK`, or a genuine hard `STOP`. Advisory / recommendation is not an authority state. The `"recommend"` autonomy level does not represent a hard household prohibition — it means the category has advisory-only authority. This is not `STOP`. It should produce `ASK` (user must decide; agent cannot proceed autonomously). `BLOCK` must not appear in V3 output. `RECOMMEND` is reserved for the intent dimension and must not be used as an authority outcome. |
| **Verdict** | **CONFLICT** |
| **Required change** | Change the `"recommend"` autonomy branch to return `"ASK"` (not `"BLOCK"`). Update the reason to something like `"This category is configured for advisory only. Your approval is required."` The concept that the agent may only recommend — not execute — is correctly modelled by `ASK` in the authority dimension; the advisory experience is then expressed through the `RECOMMEND` intent path, which is a separate pipeline entry point, not an engine output. |

---

### R8 — Fail-safe

| Field | Detail |
|---|---|
| **Engine code** | `return { "decision": "ESCALATE", "rule": "R8", "reason": "Authorization state could not be resolved safely." }` |
| **Current V2 behavior** | Returns `ESCALATE` when no other rule matched. Reached only if `autonomy_level` is a value other than `"recommend"`, `"prepare"`, `"ask"`, or `"act"`. |
| **Required V3 behavior** | Unresolved / unsafe-to-decide condition → `ASK`. `ESCALATE` is not a V3 authority name. (Contract §7, invariant 4: unknown conditions default to `ASK`.) |
| **Verdict** | **CONFLICT** |
| **Required change** | Change output `"decision"` from `"ESCALATE"` to `"ASK"`. Reason text is accurate and may be kept. |

---

## Additional findings outside R1–R8

### ACT meaning — engine is correct

The engine's `ACT` output means "authorized to proceed." It makes no claim that a purchase occurred. No change needed in the engine. The truthfulness obligation (ACT ≠ ORDERED) lives in the UI and execution layer, not in the engine.

### RECOMMEND intent path — absent from engine

`RECOMMEND` as an intent (advisory output with no purchase authority) is not a path through `decide()` at all, which is correct. The `decide()` function is the purchase authorization path. RECOMMEND cards must be generated by a separate pipeline branch that does not call `decide()` for purchase authority. This is an architectural concern, not an engine defect.

### Canonical product ID conflict — outside engine scope

`buyer_agent.py` derives canonical IDs by stripping the 3-char merchant prefix: `FM-EGGS-001[3:]` → `EGGS-001`. The catalog stores canonical IDs as `CP-EGGS-001`. The engine itself never handles canonical IDs — this discrepancy is in the pipeline above the engine. Noted here because it blocks end-to-end scenario testing; must be resolved as part of Step 2 (canonical identity resolution).

### `prohibited_merchants` field — Supabase schema must be confirmed

The contract's `AuthorizationPolicy` type includes `prohibitedMerchants?: string[]` as an optional field. Whether this field exists in the live Supabase `authorization_policies` table is unknown from static analysis alone. R2's current behavior (not-in-approved-list → `ASK`) is correct and sufficient if no explicit prohibition field exists. The `STOP` path for R2 should only be added after confirming the field is present in the live schema. Do not add a speculative `STOP` branch — `STOP` must reflect real policy evidence, not an assumed data structure.

### `log_decision` records raw engine output

`buyer_agent.py:log_decision()` writes `result["decision"]` directly to the `decision_log.decision` column. After the R1, R7, and R8 fixes, the logged values will be `ACT`, `ASK`, and `STOP` — all valid V3 authority names. If `ESCALATE` or `BLOCK` appear in any existing log rows, they represent pre-V3 data and should be treated as `ASK` by any query reading them.

---

## Implementation change summary

| Rule | Change required |
|---|---|
| R1 | `"ESCALATE"` → `"ASK"` |
| R2 | Confirm whether live Supabase schema has an explicit prohibition field. If yes: add prohibited → `"STOP"` check before not-in-approved-list → `"ASK"`. If no: no engine change required. |
| R3 | No change |
| R4 | No change |
| R5 | No change |
| R6 | No change |
| R7 | `"recommend"` autonomy branch: `"BLOCK"` → `"ASK"`; update reason text |
| R8 | `"ESCALATE"` → `"ASK"` |

---

## Pre-implementation checklist

Before modifying `decision_engine.py`:

- [ ] Confirm whether `prohibited_merchants` exists in the live Supabase `authorization_policies` table (or determine the correct field name)
- [ ] Decide Python-service vs TypeScript-port architecture (Step 4 of V3 Core sequence) — the changes above apply regardless of language
- [ ] Resolve canonical ID conflict (`CP-EGGS-001` vs `EGGS-001`) in the pipeline layer above the engine
- [ ] Write test cases for all 8 rules using the expected V3 inputs and outputs before modifying any code
