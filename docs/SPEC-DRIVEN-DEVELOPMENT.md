# Spec-driven development

Buyer’s Agent evolved from a V2 prototype to a contract-governed V3 system. The approved contract separates intent, authority and execution. AI interprets; deterministic policy authorizes; execution and evidence establish the outcome.

On August 14, 2026, the contract preceded the V2 verification and the V3 implementation commit. Four rules matched, three conflicted and one required clarification. The representative public engine implements the corrected semantics. On August 25, the execution-safety ADR preceded atomic execution persistence.

See [historical contract](historical/2026-08-14-decision-contract.md), [historical verification](historical/2026-08-14-verification.md), [implementation chronology](verification/IMPLEMENTATION-HISTORY.md), [traceability](verification/TRACEABILITY-MATRIX.md), and [representative engine](../src/decisionEngine.ts). Tests and implementation appeared together in inspected commits; strict test-first development is not established. Private commit IDs are provenance, not public links.

## Historical execution and evaluation

- [Execution-safety ADR (August 25)](adr/013-purchase-execution-safety.md) — original architecture status preserved.
- [Evaluation framework (October 7)](evals/2026-10-07-evaluation-framework.md) — historical reported results, not a new test run.

The original private documentation has two ADRs numbered 013; this export includes only the purchase-execution ADR.
