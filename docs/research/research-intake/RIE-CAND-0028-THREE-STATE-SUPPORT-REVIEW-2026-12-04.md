# RIE-CAND-0028 — Three-State Support and Transition Admissibility Review v0.1

Date: 2026-12-04
Status: **WORKING DESIGN REVIEW — NOT FROZEN — NOT EXECUTED**
Related proposals: numerical contract review v0.1; timestamp/recovery contract v0.1; design-note §§9–15.

## 1. Core distinction

The design must distinguish three separate properties:

1. **Stationary-distribution uniqueness:** whether the transition matrix A has exactly one stationary probability vector.
2. **State reachability/support:** whether every one of the three declared states can occur under the selected initialization and transition dynamics.
3. **Empirical state support:** whether the fitted sequence contains enough posterior-weighted observations/transitions to estimate and describe each state reliably.

These are not interchangeable. A unique stationary distribution does not by itself establish that all K=3 states are active or empirically supported.

## 2. Consequence for the proposed stationary initialization

For a finite Markov chain, a unique stationary distribution exists when there is exactly one closed communicating class. Any transient states receive zero stationary probability. If the HMM is initialized from that stationary distribution, those zero-mass transient states are not entered under the stationary initialization.

Therefore, if the model contract continues to require all three states as genuine supported regimes, a transition matrix with a transient state must not pass merely because its stationary distribution is mathematically unique.

A conservative candidate rule is:
- require a unique stationary distribution;
- require every component of the stationary prior to be strictly positive beyond a separately calibrated numerical floor;
- independently require posterior-weighted occupancy and effective transition support for every state;
- reject/mark unsupported if any state fails the support gates.

This is stronger than mathematical uniqueness and should be recorded as a model-admissibility rule, not hidden inside the stationary solver.

## 3. Irreducibility and periodicity

For a finite chain, irreducibility implies a unique stationary distribution with strictly positive components. Periodicity does not invalidate uniqueness or positivity. Thus:
- periodic irreducible matrices should be included as valid stationary-prior solver fixtures;
- reducible matrices with one closed class and transient states should test the distinction between unique prior and three-state support;
- matrices with multiple closed classes should fail the uniqueness requirement;
- irreducibility/communication structure should be evaluated separately from numerical condition diagnostics.

Do not reject a matrix solely because it is periodic. Do not treat solver convergence as proof of irreducibility or uniqueness.

## 4. Transition support diagnostics

The successor protocol should report, per state:
- stationary prior component;
- posterior-weighted occupancy sum and effective occupancy;
- expected incoming and outgoing transition counts;
- self-transition probability and implied dwell-time diagnostic;
- row/column support and communication-class classification;
- whether any probability floor was activated.

A row with zero expected outgoing transition mass is not repaired by applying a probability floor. It must be classified as unsupported/undefined and handled by a predeclared failure rule. Likewise, a state with zero posterior-weighted occupancy cannot be rescued by a numerically valid transition row.

## 5. Manifest successor requirements

Add separate cases for:
- irreducible periodic K=3 matrix: unique positive stationary prior; periodicity alone is not failure;
- reducible K=3 matrix with one closed class plus transient state: unique stationary prior but three-state support failure;
- reducible matrix with multiple closed classes: non-unique stationary prior failure;
- irreducible matrix with weak empirical occupancy: solver passes but empirical support gate may fail;
- zero expected transition count for a state: no floor-manufactured transition row;
- near-absorbing but irreducible matrix: report dwell diagnostics; disposition remains unresolved until a justified persistence gate is frozen.

The report must keep solver status, structural transition status, and empirical support status as separate fields.

## 6. Open decisions

- numerical floor for positive stationary mass, calibrated without confusing numerical zero with a genuinely rare state;
- empirical occupancy/effective-count gates and whether the existing provisional p_k<0.05 or N_k<500 rule remains appropriate;
- definition of effective transition count and minimum outgoing support;
- whether all K=3 states are mandatory for VALID, or whether a lower-state-count fallback is prohibited and the candidate must fail closed;
- source-independent rationale, if any, for a maximum dwell-time or minimum exit-probability gate.

No numeric threshold is selected here. The provisional occupancy rules remain uncalibrated.

## 7. Execution and evidence boundary

This is a conceptual review only. No generator, fit, code, test, market-data request, YATL outcome read, protected-data read, or performance evaluation was performed. No authorization is granted for Development, OOS, crisis, forward, P10, or live work.