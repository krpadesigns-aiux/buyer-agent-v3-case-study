# Requirements traceability

Static comparison against [public representative engine](../../src/decisionEngine.ts), not a new test run.

| Rule | Original V2 audit | V3 required | Public code |
|---|---|---|---|
| R1 | Conflict | Missing policy ASK | ASK |
| R2 | Ambiguous | Unknown ASK, explicit prohibition STOP | Both branches present; live persistence not verified |
| R3 | Match | Unauthorized switch ASK | ASK |
| R4 | Match | Above ceiling ASK | ASK |
| R5 | Match | Unfamiliar without allowance ASK | ASK |
| R6 | Match | Substitution without allowance ASK | ASK |
| R7 | Conflict | Advisory/prepare/ask ASK; act ACT after checks | Matches |
| R8 | Conflict | Unresolved ASK | ASK |

Execution requirements (separate from authority): atomic claim, final-total recheck, uncertain outcome reconciliation, and evidence before purchase-success UI. Historical ADR and later commits support design and implementation history, not production readiness. No tests rerun in this review; reported 130+ count not independently verified.
