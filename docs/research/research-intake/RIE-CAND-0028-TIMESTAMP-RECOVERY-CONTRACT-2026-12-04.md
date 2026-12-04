# RIE-CAND-0028 — Timestamp and Recovery Contract Proposal v0.1

Date: 2026-12-04
Status: **WORKING DESIGN — NOT FROZEN — NOT IMPLEMENTED — NO EXECUTION AUTHORIZATION**
Scope: clarify the time boundary and deterministic recovery semantics required by design-note §15.

## 1. Canonical observation timestamp

Proposed canonical timestamp: **UTC bar-close time**.

For each one-hour bar:
- The bar represents the half-open interval [open_time, close_time).
- Its canonical key is close_time in UTC, exactly on an hourly boundary.
- A close is admissible only after the source declares that bar final.
- The return observation keyed by close_time t is ln(C_t / C_(t-1)); it requires both consecutive closes for the same asset.
- BTCUSDT and ETHUSDT must have the same close_time key. A missing, duplicated, non-hour-aligned, non-final, or mismatched key invalidates the joint observation.
- No forward-fill, nearest-time join, or silent source/venue substitution is permitted.

The exact venue, source finality semantics, correction behavior, and any publication-latency allowance remain open and must be specified in the source contract before freeze.

## 2. Monthly cutoff and training-window convention

Proposed UTC cutoff T: 00:00 UTC at the first calendar day of each month, after all source bars closing at or before T have passed the declared finality check.

Proposed training observation interval: **(T − 730 calendar days, T]**, using close_time keys. The left boundary is exclusive; the cutoff observation at T is included if both assets' bars are final and valid. This yields at most 17,520 hourly return timestamps in a complete 730-day window.

The first new post-refit observation must have close_time strictly greater than T. No observation after T may affect parameter estimation, stationary-prior calculation, or the published refit endpoint posterior.

This is a proposed convention, not a frozen source contract. The exact monthly schedule must be reconciled with source candle timestamp semantics before implementation.

## 3. Stationary distribution: mathematical admissibility

For a finite row-stochastic transition matrix A, at least one stationary distribution exists. It is unique exactly when the chain has one closed communicating class; irreducibility is sufficient but stronger than necessary. Periodicity does not, by itself, destroy uniqueness.

For a three-state matrix, the proposed solver contract should therefore:
1. Validate A as finite, non-negative, and row-stochastic within the frozen tolerance.
2. Determine whether the stationary distribution is unique; do not infer uniqueness merely from solver convergence.
3. Solve (Aᵀ − I)πᵀ = 0 with 1ᵀπᵀ = 1 using a pinned deterministic linear-algebra procedure.
4. Verify π≥0, sum(π)=1, and the stationarity residual πA−π against separately frozen tolerances.
5. Fail closed if uniqueness cannot be established or the numerical solution violates the constraints.

A reducible chain with one closed class may still have a unique stationary distribution, even if some transient states have zero stationary mass. Whether such a transition matrix is admissible for this HMM is a separate model-support decision; the solver must not silently conflate “unique stationary distribution” with “all states adequately supported.”

No uniform-prior fallback, arbitrary eigenvector selection, or power-iteration convergence assumption is allowed.

## 4. Recovery boundary after feed corruption

The recovery rule must distinguish corruption in the fitted training window from corruption after the latest refit cutoff.

### 4.1 Defect within the current model's training window

If a missing, duplicated, stale, non-final, out-of-order, or corrected source candle changes any return observation in the 730-day training window, invalidate the current fitted model version. Do not continue emitting VALID outputs under parameters fitted to a now-invalid training window. Rebuild the canonical training input and perform a newly authorized deterministic refit before restoring VALID.

### 4.2 Defect after the latest refit cutoff

If the defect is strictly after T and does not alter the training window:
- emit UNKNOWN from the first affected return timestamp;
- invalidate all downstream filtered states that depend on the affected observation;
- after the canonical sequence is restored, replay from the last trusted filter checkpoint strictly before the earliest affected return;
- if no such checkpoint is available, replay from the published refit endpoint posterior at T through the restored contiguous sequence;
- restore VALID only after replay parity and input-integrity checks pass.

A correction to close C_t affects both return x_t and x_(t+1), because each uses C_t. The earliest affected return timestamp must therefore be computed from the return definition, not assumed to equal the corrected candle's timestamp alone.

### 4.3 Checkpoint and correction retention

Every trusted checkpoint must bind to model version, last processed close_time, canonical input-sequence hash, posterior vector, and numerical/runtime version. A checkpoint with a mismatched model version or input hash is unusable.

The source contract must define how far back historical corrections can arrive and how they are detected. Until that is known, the replay policy cannot be considered complete or frozen.

## 5. Required successor-manifest cases

Add deterministic fixtures for:
- exact left/right training-window boundary inclusion and exclusion;
- a bar closing exactly at T and the first bar strictly after T;
- missing/misaligned close_time between assets;
- a corrected close C_t proving invalidation of x_t and x_(t+1);
- corruption inside the training window forcing model invalidation/refit;
- corruption after T forcing UNKNOWN and replay from a trusted checkpoint;
- absent/mismatched checkpoint forcing replay from the refit endpoint;
- a periodic irreducible transition matrix with a unique stationary distribution;
- a reducible matrix with one closed class and a unique stationary distribution;
- multiple closed classes with non-unique stationary distributions;
- unique stationary distribution with transient states, to keep solver uniqueness separate from state-support admissibility.

These are design cases only; no fixture has been generated or executed.

## 6. Open blockers before freeze

- canonical market-data venue and exact candle timestamp/finality contract;
- late-correction detection horizon and retention policy;
- deterministic checkpoint storage and integrity/hash format;
- stationary solver implementation, uniqueness test, and calibrated numerical tolerances;
- policy for a mathematically unique stationary prior that assigns zero mass to one or more states;
- exact source publication latency and refit operational cutoff.

## 7. Safety boundary

No market data was requested or accessed; no synthetic sequence was generated; no model was fitted; no test or software execution was performed. No YATL outcome, Audit Holdout, recent reserve, or P10 data was accessed. This proposal grants no Development, performance, OOS, crisis, forward, P10, or live authorization.