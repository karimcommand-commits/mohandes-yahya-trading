# RIE-CAND-0028 — Numerical Contract Review v0.1

Date: 2026-12-04
Status: **DESIGN REVIEW ONLY — NOT FROZEN — NO EXECUTION AUTHORIZATION**
Reviewed: design-note §§11–12 and §15; synthetic manifest v0.1.

## 1. Review conclusion

The estimation contract is materially more reproducible than the initial draft, but §12.5 still leaves choices that affect model identity and failure behavior. Two issues need explicit correction before a successor manifest or implementation plan is prepared:

1. A transition-matrix condition number alone does not detect near-absorbing states. A matrix close to the identity can be well-conditioned while implying extremely long expected dwell times.
2. The manifest currently expects rejection of near-absorbing transitions, but the design has no frozen maximum dwell-time, minimum exit-probability, or other admissibility rule. That expected rejection is therefore not yet justified.

No numeric threshold should be invented to close either gap.

## 2. Recommended deterministic contract choices

### 2.1 Transition initialization and restart diversity

Do not leave the transition perturbation as an optional implementation detail. Retain deterministic restart-specific perturbations if the 32-restart budget is intended to explore distinct basins; define the exact PRNG, domain separation, perturbation distribution/range, and row-normalization order in the frozen protocol. The restart seed must be derived only from protocol version, training-window end, and restart index.

If the perturbation is removed, the protocol must separately define how restarts differ; otherwise repeated identical initial parameter sets provide no meaningful restart diversity. In either case, no restart may be selected using validation, future, or trading outcomes.

### 2.2 Transition probability floor

Specify the operation order explicitly:
1. calculate expected transition counts from the E-step;
2. normalize each non-empty row to probabilities;
3. apply the declared elementwise probability floor;
4. renormalize each row to sum to one;
5. validate finite values, non-negativity, and row sums.

The protocol must define behavior for a row with zero/undefined expected transition mass before flooring. Flooring must not silently manufacture an admissible transition row from an unsupported state.

### 2.3 Covariance floor

Specify the floor as a lower bound applied to each state/asset variance in the constrained M-step, with the floor expressed relative to the pooled training-window variance as already proposed. Record floor activation separately for every state and asset at every iteration.

“Persistent floor activation” must be operationally defined over a declared set of iterations/restarts and calibrated synthetically. A fit must not be rejected merely because the floor activates once during an early iteration; persistent domination is the relevant failure mode.

### 2.4 Transition-matrix diagnostics

Use at least two distinct diagnostic families; do not collapse them into one condition-number threshold:

- **Numerical rank/conditioning:** singular values and the 2-norm condition number of A, with deterministic numerical-library/backend requirements.
- **Persistence/dwell behavior:** diagonal self-transition probabilities and implied expected dwell times 1/(1-A_ii), with explicit handling as A_ii approaches 1.

Near-identical rows can cause rank deficiency or poor conditioning. Near-absorbing rows instead require a dwell/persistence gate; they are not reliably detected by condition number. The manifest's near-absorbing fixture must remain EXPECTED-OUTCOME-UNRESOLVED until a data-independent maximum dwell-time or minimum exit-probability rationale is specified. Do not label every persistent regime invalid without such a rationale.

### 2.5 Likelihood monotonicity and convergence

Retain the §12.1 relative-improvement definition, but freeze a single explicit rule for round-off-sized negative changes. A negative change within tolerance may be treated as zero for the convergence counter only if the underlying parameter update remains finite and admissible; a decrease beyond tolerance terminates the restart as NUMERICAL_FAILURE. Record raw and adjusted likelihood differences separately. The tolerance must be tied to the pinned backend and synthetic reference tests.

### 2.6 Serialization and deterministic execution

The frozen protocol must pin:
- Python/runtime and numerical library versions;
- CPU/backend behavior where relevant;
- dtype and byte order;
- array ordering and state-label ordering;
- serialization format and floating-point representation;
- canonical metadata ordering and hash procedure;
- whether parity is bitwise or tolerance-based.

For cross-environment reproducibility, do not claim bitwise identity unless the backend contract guarantees it. Within the pinned environment, deterministic replay should be exact where feasible; across supported environments, use a separately declared numerical parity tolerance.

## 3. Stationary-prior solver — §15.2

A finite stochastic transition matrix has at least one stationary distribution, but uniqueness is not guaranteed for reducible chains. Periodicity does not by itself imply non-uniqueness. Therefore, a power-iteration solver that assumes convergence should not be adopted without addressing periodic matrices.

A deterministic candidate procedure for review is to solve the constrained linear system:
- (Aᵀ − I)πᵀ = 0;
- replace one linearly dependent equation with sum(π)=1;
- use a deterministic pivoting/tie-break rule;
- verify non-negativity, normalization, stationarity residual, and uniqueness/admissibility;
- fail closed if the solution is numerically unstable or non-unique under the frozen criterion.

This is a proposal for a solver contract, not an approved implementation. The exact pivoting method, residual tolerance, and uniqueness test require synthetic verification. Do not silently substitute a uniform prior or an implementation-dependent eigenvector.

## 4. Required manifest corrections

A successor manifest should:
- split transition degeneracy into near-identical-row/rank-deficient cases and near-absorbing/high-dwell cases;
- remove the unconditional REJECT expectation for near-absorbing matrices until a dwell-time gate is justified;
- include zero-transition-count/unsupported-row cases;
- record singular-value, condition-number, diagonal-persistence, and implied-dwell diagnostics separately;
- include stationary-prior uniqueness, periodic-chain, and invalid-solver fixtures;
- record raw likelihood monotonicity and convergence-counter behavior;
- test covariance-floor activation at early, intermittent, and persistent levels;
- include pinned-environment and serialization metadata in required reports.

## 5. Execution boundary

This review is design-only. No synthetic data was generated, no HMM was fitted, no software test was run, no market data was requested, and no protected or YATL outcome data was accessed. It grants no Development, performance, OOS, P10, or live authorization.