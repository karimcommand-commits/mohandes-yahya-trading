# RIE-CAND-0028 — Synthetic Manifest Audit v0.1

Date: 2026-12-04
Status: **DESIGN REVIEW ONLY — NO EXECUTION — NO PERFORMANCE AUTHORIZATION**
Reviewed artifacts:
- `RIE-CAND-0028-SYNTHETIC-SCENARIO-MANIFEST-v0.1.json` (blob SHA observed: `f0387b0601de6c7ab93c7eda848079b5ec6aeccb`)
- `RIE-CAND-0028-YATL-ADAPTATION-DESIGN-NOTES-2026-12-04.md` §15 (blob SHA observed: `e37088599de421b0d72bb3403176ae66a7cb4214`)

## 1. Audit conclusion

The v0.1 manifest covers the original §9–§13 synthetic plan, but it does **not** yet fully cover the causal-filter and monthly-refit handoff contract added in design-note §15. It must not be treated as an implementation-ready or freeze-ready test manifest.

A versioned successor should update its contract reference from §§9–13 to §§9–15 and add the cases below. The existing v0.1 file should remain unchanged as historical evidence.

## 2. Missing §15 coverage

| Required behavior from §15 | v0.1 coverage | Required successor case |
|---|---|---|
| Unique stationary prior π=πA, deterministic solve, residual/normalization checks, invalid/non-unique failure | Not explicit | Prior-solver determinism, residual, normalization, uniqueness and failure fixtures |
| Forward recursion parity against an independent implementation | Prefix/no-lookahead exist, but no independent oracle | Fixed synthetic sequences with independently computed log-space filter reference |
| Monthly refit handoff | No dedicated case | Refit endpoint posterior parity after training-window refilter |
| No post-cutoff dependency | No dedicated refit-cutoff assertion | Perturb all observations strictly after T; refit endpoint output must remain invariant |
| No historical-path leakage after refit | Not covered | Assert refiltered historical diagnostics are not exposed as historical real-time outputs |
| Invalid-feed recovery | Feed corruption and rebuild are described generally | Assert invalidation, exact replay boundary, deterministic rebuild, and recovery parity |
| Complete filter-state serialization/restart | Serialization parity currently emphasizes model metadata/output | Serialize/reload the complete posterior/filter state and compare the next-step output |

## 3. Contract references and unresolved dependencies

The manifest header currently references only design-note §§9–13. A successor should reference §§9–15 and identify the exact design-note revision/hash.

The following §15 dependencies remain intentionally unresolved and must be fixed before test implementation:
- stationary-distribution solver and admissibility/uniqueness criterion;
- numerical residual and normalization tolerances;
- exact UTC refit cutoff and training-window boundary inclusion convention;
- exact replay boundary after a missing/corrected candle and correction-retention policy;
- exact serialization precision/backend and parity tolerance.

These are specification blockers, not values to guess during testing. Calibration may inform numerical tolerances only after the solver, test equations, synthetic envelope, and calibration/confirmation separation are frozen.

## 4. Recommended successor test additions

1. **X-06 — Stationary-prior solver:** deterministic output for a fixed transition matrix; verify πA=π, sum(π)=1, non-negativity; invalid/non-unique cases must fail closed. No uniform-prior fallback.
2. **X-07 — Forward-filter reference parity:** compare each filtered posterior with a separately implemented deterministic log-space reference on fixed synthetic sequences.
3. **X-08 — Monthly refit handoff:** refit on a synthetic 730-day window, initialize from the accepted stationary prior, filter from the first training observation, and compare the published endpoint posterior with an independent reference.
4. **X-09 — Cutoff isolation and historical-path non-publication:** perturb post-cutoff observations and prove the refit endpoint is unchanged; assert that re-filtered historical values are not labelled or emitted as historical real-time decisions.
5. **X-10 — Invalid-feed replay and complete-state restart:** inject a defect, require UNKNOWN, restore the canonical sequence, replay from the frozen boundary, then serialize/reload the complete filter state and verify next-step parity.

These are proposed test definitions only. Exact tolerances and boundary rules remain blocked by the unresolved dependencies above.

## 5. Existing manifest issues retained

- The manifest's seed and sequence-length proposals remain design inputs, not evidence that the generator is calibrated or adequate.
- Several adversarial fixtures describe expected failure classes without yet defining complete fixture bytes/content hashes and all input parameters.
- The stochastic manifest still needs an exact RNG algorithm/version and a fully specified domain-separated stream derivation before reproducibility can be claimed.
- The 10 scenario families and 5 original cross-cutting cases remain useful coverage, but are insufficient without the §15 additions above.

## 6. Safety and execution boundary

No generator was run, no HMM was fitted, no software test was executed, no market data was requested, and no YATL outcome, Audit Holdout, recent-reserve, or P10 data was accessed. This audit grants no Development, performance, OOS, P10, or live authorization. The candidate remains diagnostic-only and paper/research-only.

**Disposition:** retain manifest v0.1 unchanged; prepare a separately versioned successor only after the unresolved §15 contract dependencies are specified.