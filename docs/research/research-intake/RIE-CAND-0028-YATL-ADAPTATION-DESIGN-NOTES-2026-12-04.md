# RIE-CAND-0028 — YATL Adaptation Design Notes

Date: 2026-12-04
Status: **WORKING DESIGN NOTE — NOT FROZEN — NO PERFORMANCE AUTHORIZATION**
Work mode: `CHAT_DIRECTOR`
Candidate: `RIE-CAND-0028`

## 1. Purpose

Preserve the newly identified design decisions and repository consistency issue before the next research step. This note supplements, and does not silently amend, the existing source-method assessment. It is not a preregistration and authorizes no model fitting against YATL outcomes.

## 2. Queue-priority inconsistency found during repository review

The current repository contains conflicting statements:

- `RIE-005-GEN2-REPRODUCTION-QUEUE.md` still lists 0027 in Queue A ahead of 0028 in Queue B.
- `RIE-005-GEN2-METHOD-EXTRACTION-STATUS.md` records 0027 as **CANONICAL COMPLETE / 0 PROPOSALS**, records 0028 as the next method assessment, and its 2026-12-04 closeout authorizes bounded 0028 adaptation design as the next RIE action.
- `docs/research/alpha-factory/EXECUTION-BOARD.md` also identifies 0028 as the current package.

The older queue-consequence paragraph in the status file says 0027 becomes next eligible after its source blocker is resolved. That statement is stale relative to the later canonical GEN2-003 closeout: 0027 has already been executed once and closed with zero proposals; no same-evidence rescue is allowed.

**Working interpretation:** 0027 is closed and must not be re-queued on the spent evidence. 0028 is the next authorized RIE design task, consistent with the latest status closeout and execution board. This interpretation must be reconciled explicitly in the authoritative queue/status documents before any future Development authorization. This note does not edit those existing files.

## 3. HMM design decision that must remain open

The source paper's described model uses zero-mean Gaussian emissions with state-specific covariance structures. The candidate hypothesis and some existing YATL registry language use bull/stable/bear terminology.

These are not automatically equivalent:

- A zero-mean, covariance-only HMM can describe volatility/correlation or risk regimes, but does not inherently identify directional bull versus bear states.
- Adding state-specific means may support directional state interpretation, but is a material YATL adaptation beyond the source-faithful covariance-only specification.

**Decision not frozen:** compare and explicitly choose between:
1. source-faithful zero-mean covariance-only model, with states interpreted as risk/correlation regimes; or
2. an explicitly labelled YATL adaptation with state-specific means and covariance, with additional complexity and validation burden.

Do not label covariance-only states Bull/Stable/Bear without a defensible training-only mapping and evidence that the states actually separate direction.

## 4. Other unresolved design dimensions

The following remain open and must be fixed in a bounded design packet before preregistration:

- observation universe: source-faithful daily BTC, YATL BTC-only, or joint BTC/ETH;
- sampling interval and venue/data-source scope;
- observation vector and treatment of return, volatility, and cross-asset dependence;
- fit window, warm-up, and refit cadence;
- state-count policy and total model-selection/restart budget;
- covariance form and numerical regularization;
- deterministic initialization, seed derivation, convergence tolerance, and iteration cap;
- training-only state canonicalization and weak-separation/tie handling;
- filtered probabilities only, with prefix-invariance test; smoothed probabilities prohibited for decision-time use;
- UNKNOWN behavior for missing data, degenerate states, and failed fits;
- diagnostic-only versus any later eligibility-gate role;
- if later used for eligibility: probability thresholds, hysteresis, exposure bounds, and opportunity-preservation gates;
- state stability, false activation/deactivation, recognition lag, missed opportunity, loss-before-shutdown, re-entry lag, and false re-entry metrics;
- exact likelihood-ratio null/alternative and calibration assumptions for any state-count test.

## 5. Safety and evidence boundary

Until a separate design is accepted and preregistered:

- no Development or performance run;
- no parameter tuning against candidate outcomes;
- no Fresh OOS, 2025-2026 Audit Holdout, or recent-reserve access;
- no P10 read/write;
- P11 remains locked;
- no runtime, exchange account, API, or execution-permission changes;
- PAPER / RESEARCH ONLY remains in force; no live trading authorization.

A regime detector's classification or forecast quality is not, by itself, evidence of net trading edge.

## 6. Next allowed action

Complete the bounded 0028 YATL adaptation design in `CHAT_DIRECTOR`, first resolving the model-meaning choice in Section 3 and documenting the queue-priority reconciliation. Keep the design explicitly **NOT FROZEN** until all required choices and tests are specified.

## 7. Repository review references

- `docs/research/research-intake/RIE-005-GEN2-REPRODUCTION-QUEUE.md`
- `docs/research/research-intake/RIE-005-GEN2-METHOD-EXTRACTION-STATUS.md`
- `docs/research/research-intake/RIE-CAND-0028-METHOD-ASSESSMENT-ADDENDUM-2026-12-04.md`
- `docs/research/alpha-factory/EXECUTION-BOARD.md`

This note records the discrepancy and design issues; it does not claim that the queue files have been reconciled or that the adaptation design is complete.


## 8. Further methodological review — emission meaning and state-count risk

A focused literature review on 2026-12-04 reinforces two design constraints.

### 8.1 Zero-mean covariance states are not directional bull/bear states

For a Gaussian emission with state-specific covariance but a common zero mean, the state-dependent likelihood changes through dispersion and dependence structure, not through a state-specific conditional expected return. Such a model may identify volatility/correlation or risk regimes. It does not, by itself, establish directional bull/stable/bear regimes.

Therefore the registry's directional bull/stable/bear wording must not be treated as source-faithful evidence. Before preregistration, explicitly choose one of:

- **Source-faithful risk-regime detector:** retain zero-mean emissions and interpret states only through training-derived risk/covariance characteristics; or
- **Directional YATL adaptation:** add state-specific conditional means (and specify whether covariance also varies), explicitly acknowledge this is a different model from the source, and account for its additional parameters and validation burden.

A covariance-only state must not be assigned a directional name merely by sorting volatility or covariance statistics.

### 8.2 State count is not the number of economic regimes

Pohle et al. (2017) document practical pitfalls in HMM order selection, including information criteria favoring excessive states when interpretable regimes are the goal. A 2026 study further shows that additional states can compensate for restrictive/misspecified emission distributions rather than correspond to additional scientific regimes.

Consequently:
- a three-state result is not automatically evidence for three economic regimes;
- state-count selection must be justified by the intended statistical object, not by a preferred market narrative;
- assess state occupancy, separation, transition stability, residual/emission adequacy, and reproducibility across time windows;
- if extra states mainly split one broad distributional pattern, prefer a simpler adequate model or a richer emission family only under a separately bounded design.

### 8.3 Identifiability and practical diagnostics

HMM parameter identification depends on structural conditions; label permutation is not the only possible problem. State-dependent distributions that are insufficiently distinct, weakly occupied states, or poorly conditioned transition structures can make estimates practically unstable.

The design should therefore report, per training fit:
- state occupancy and effective sample support;
- pairwise emission separation;
- transition-matrix rank/conditioning diagnostics where numerically meaningful;
- near-duplicate state detection;
- covariance eigenvalue/floor activity;
- fit-to-fit parameter/state consistency after training-only label alignment;
- explicit rejection/failure when a state is unsupported or indistinguishable.

Do not silently merge, rename, or drop states after seeing evaluation outcomes.

### 8.4 Design consequence — diagnostic first

The conservative first role is **diagnostic-only**, with filtered probabilities and frozen training-derived state descriptions. Any later use as a trade-eligibility gate or exposure controller must be a separately specified candidate and must demonstrate incremental value against a frozen ungated control, while preserving opportunity and respecting all existing evidence locks.

### 8.5 Additional literature reviewed

- Pohle, Langrock, van Beest & Schmidt (2017), *Selecting the Number of States in Hidden Markov Models — Pitfalls, Practical Challenges and Pragmatic Solutions*: https://arxiv.org/abs/1701.08673
- *Extra hidden states under emission misspecification in hidden Markov models* (first published 2026-10-14): https://onlinelibrary.wiley.com/doi/full/10.1111/stan.70042
- Alexandrovich, Holzmann & Leister (2016), *Nonparametric identification and maximum likelihood estimation for hidden Markov models*: https://doi.org/10.1093/biomet/asw001
- Renne, *Introduction to Time Series*, regime-switching chapter (label switching, local optima, degenerate fits): https://jrenne.github.io/TimeSeries_Bookdown/regime-switching.html

These sources inform model specification and diagnostics only. No YATL data or performance evidence was accessed, and no performance run is authorized.


## 9. Conservative candidate specification — v0.1 (working, not frozen)

This section records a concrete default design to reduce ambiguity in the next review. It is a proposal for specification only; it does not authorize fitting, Development evaluation, or performance measurement.

### 9.1 Intended statistical object and scope

**Primary interpretation:** a two-asset, zero-conditional-mean risk-regime diagnostic. The latent state describes the conditional dispersion of synchronized BTC and ETH returns. It is not a directional forecast and does not issue trade instructions.

**Proposed initial scope:** BTCUSDT and ETHUSDT Spot, 1-hour bars, UTC-aligned close timestamps, Long/Cash research context. Use one explicitly named canonical data source/venue in the eventual protocol; venue aggregation is not silently permitted. This preserves the candidate's two-asset scope while avoiding an unbounded multi-venue architecture.

### 9.2 Observation definition

For each fully closed hourly bar t, define the two-dimensional observation:

- r_BTC,t = ln(C_BTC,t / C_BTC,t-1)
- r_ETH,t = ln(C_ETH,t / C_ETH,t-1)
- x_t = [r_BTC,t, r_ETH,t]

Returns remain in decimal log-return units. Do not append future-derived labels, rolling statistics, or centered/full-sample transformations. Do not standardize using validation/test data. If a training-only transformation is later proposed, its fit/apply timestamps and frozen parameters must be specified explicitly.

A row is valid only when both asset closes for t and t-1 are present, final, and aligned to the same UTC bar boundary. Do not forward-fill missing candles. Any missing, stale, duplicated, or non-final input makes the current output UNKNOWN until valid inputs and a valid fitted model are restored. The exact venue/data-quality contract remains to be specified before freeze.

### 9.3 Emission and transition model

**Primary source-faithful form:** K=3 as a fixed reference configuration; first-order time-homogeneous Markov transitions; zero-mean bivariate Gaussian emissions with state-specific diagonal covariance:

- x_t | z_t=k ~ N(0, diag(σ²_BTC,k, σ²_ETH,k))
- P(z_t=j | z_t-1=i) = A_ij

Diagonal covariance is proposed because it matches the source paper's selected form and limits parameter count. It intentionally does not model state-specific BTC/ETH residual correlation. A full-covariance variant, state-specific means, alternate K, or additional features are separate model variants and must not be substituted silently.

K=3 is a source-informed reference, not a claim that three economic regimes exist. K=2 and K=4 may be recorded only as predeclared structural sensitivity checks if later authorized; they must not be selected opportunistically by whichever gives the best trading result.

### 9.4 Causal inference and output contract

At decision time t, calculate the filtered posterior P(z_t=k | x_1,...,x_t) using observations available through the close of bar t only. Smoothed posteriors that condition on x_(t+1) or later are prohibited for any time-t output.

The implementation must pass a prefix-invariance test: running the filter on data ending at t must produce the same time-t filtered posterior as running it on a longer series and reading the stored filtered posterior at t, subject only to documented numerical tolerance and identical frozen model parameters. Future rows must never revise a previously emitted decision-time posterior.

Output fields should be limited to timestamp, model/version identifier, input-validity status, filtered state probabilities, training-derived risk-state description, and explicit status (VALID / UNKNOWN / MODEL_FAILURE). No order, exposure, or buy/sell field is part of this diagnostic candidate.

### 9.5 Training-only state descriptions

Resolve label permutation using training data only. For the diagonal zero-mean model, a proposed deterministic ordering is ascending total variance score σ²_BTC,k + σ²_ETH,k, described as lower-, intermediate-, and higher-dispersion states. This is a risk ordering only; it must not be called bull/bear.

If two states are tied or insufficiently separated under a preregistered tolerance, do not force an arbitrary semantic label: report ambiguous ordering and mark the relevant state interpretation UNKNOWN. The alignment rule and tolerance must be frozen before any evaluation period is inspected.

### 9.6 Estimation and failure handling

Before any authorized fit, freeze: training-window definition, refit cadence, minimum sample support, deterministic initialization/seed derivation, bounded restart count, optimizer/convergence tolerances, iteration cap, covariance eigenvalue floor, transition-probability constraints, and tie-breaking rules.

Every restart must be reproducible from recorded inputs and seed. Select among converged admissible fits by a predeclared training-only likelihood rule; never choose based on validation/test or trading outcomes. If no admissible fit converges, a state is unsupported, covariance regularization dominates, or transition estimates are numerically degenerate, return MODEL_FAILURE/UNKNOWN rather than silently falling back to a different model.

The numeric choices for window length, refit cadence, minimum occupancy, restart budget, covariance floor, and convergence tolerances are intentionally **not frozen** in this note. They require a separate data-independent specification rationale and synthetic/unit-test plan before preregistration.

### 9.7 Minimum non-performance verification suite

Before any market-performance evaluation is even considered, a future implementation review should require:

1. deterministic replay: identical input and seed produce identical parameters and filtered outputs within a fixed numerical tolerance;
2. prefix invariance and no-lookahead tests;
3. timestamp, duplicate, missing-candle, and non-final-candle rejection tests;
4. synthetic recovery tests on known two-state/three-state data, including overlapping and weakly separated emissions;
5. label-permutation alignment tests using training data only;
6. failure tests for empty/unsupported states, singular or near-singular covariance, non-convergence, and degenerate transition matrices;
7. serialization/reload parity and versioned output-schema tests.

Passing software tests establishes implementation integrity only. It does not establish regime usefulness, incremental trading edge, or permission to access protected evaluation data.

### 9.8 Explicitly deferred choices

The following must remain open until separately justified and frozen: canonical venue/data source; exact candle-finalization and late-data policy; training-window length and warm-up; refit schedule; minimum occupancy/separation thresholds; restart budget and numerical tolerances; sensitivity-model handling; and whether a later, separately governed candidate should test any eligibility-gate role.

**Current status remains:** WORKING DESIGN v0.1 — NOT FROZEN — NO PERFORMANCE AUTHORIZATION — DIAGNOSTIC ONLY.


## 10. Resolution of the four open design issues — v0.2 working proposal

This section resolves the four review findings into explicit defaults. It remains a working specification, not a frozen preregistration. The choices below authorize documentation and later software-only test design; they do not authorize market-data fitting, Development evaluation, or performance runs.

### 10.1 State descriptions: preserve the two-asset risk signature

The scalar sum-of-variances ordering proposed in §9.5 is withdrawn as the semantic labeling rule because it can conceal offsetting BTC/ETH risk profiles.

For each fitted state k, retain the ordered variance pair:

- q_BTC,k = σ²_BTC,k / V_BTC,train
- q_ETH,k = σ²_ETH,k / V_ETH,train

where each V_asset,train is the corresponding pooled variance calculated on that fit's training window only. These ratios are descriptive normalization values, not extra model inputs.

Canonical state IDs are assigned deterministically by lexicographic ordering of (q_BTC,k, q_ETH,k), using a preregistered numerical tie tolerance. IDs are identifiers only; they do not imply an economic rank.

Semantic descriptions use the two-dimensional signature:
- lower dispersion on both assets only when both ratios are lower than the comparison state's ratios beyond the frozen tolerance;
- higher dispersion on both assets only when both are higher beyond tolerance;
- otherwise describe the state as a mixed BTC/ETH risk profile and do not force it into a single low-to-high ladder.

Store the two ratios and the raw variances with every model version. If states cannot be separated reproducibly under the eventual synthetic-test-calibrated tolerance, mark the state interpretation AMBIGUOUS and the model output UNKNOWN rather than forcing labels. No Bull/Bear/Stable names are permitted for this zero-mean model.

### 10.2 Canonical data source and candle integrity

Proposed canonical source: Binance Spot public market-data candles for BTCUSDT and ETHUSDT, with no account credentials, trading endpoints, order permissions, or private account data. This is a data-source choice only; it does not authorize API-key creation or exchange interaction.

Contract:
- interval: 1h; timestamps normalized to UTC;
- one venue only; no cross-venue aggregation, silent source substitution, or forward filling;
- use only exchange-finalized candles; a candle is eligible only after its close boundary has passed and the source marks/returns it as closed;
- align both assets on the same UTC interval; require valid closes at t and t-1 for both assets;
- reject duplicate timestamps, non-monotonic rows, missing bars, non-finite/non-positive closes, and inconsistent interval boundaries;
- if a historical candle is corrected or arrives late, invalidate the affected sequence and rebuild from the canonical source before producing a new model output; never revise a previously emitted timestamp silently;
- persist source name, symbol, interval, retrieval time, candle open/close timestamps, and a content checksum in any future dataset manifest.

If the canonical source cannot supply a complete and consistent history, the model status is DATA_UNAVAILABLE. Do not substitute another venue without a separately versioned design amendment. The source selection must be rechecked against the actual data contract before any future implementation; no market data was accessed for this review.

### 10.3 Training window, warm-up, and refit schedule

Proposed default:
- rolling training window: the immediately preceding 730 calendar days of valid, synchronized hourly observations;
- minimum history: the full 730-day window; otherwise status DATA_INSUFFICIENT and no fitted state output;
- scheduled refit: once per UTC calendar month, using only observations whose hourly bars were finalized before the refit cutoff;
- between scheduled refits, keep parameters fixed and update only the causal filtered posterior as each new finalized synchronized bar arrives;
- no event-triggered refits, ad hoc refits, or parameter changes based on observed evaluation outcomes;
- at month boundary, if the refit fails any admissibility check, retain no stale model as if it were current: output MODEL_FAILURE/UNKNOWN until a valid scheduled fit is available under the same frozen protocol.

A 730-day rolling window is selected as a conservative initial engineering default to expose the model to multiple market conditions while keeping the estimation sample bounded; it is not claimed to be statistically optimal. Monthly refitting limits parameter churn and makes the schedule reproducible. These defaults must be challenged using synthetic regime-switching tests and software-only timing/replay tests before preregistration. Any change requires a new versioned rationale, not silent tuning.

### 10.4 State support, separation, and stability gates

For each training fit, calculate posterior effective occupancy N_k = sum_t P(z_t=k | x_1:t) over the training observations, and occupancy share p_k = N_k / T. A fit is inadmissible if any state has either p_k < 0.05 or N_k < 500. These are conservative provisional engineering floors, not empirically optimized thresholds; their behavior must be checked on synthetic data before freeze.

Also reject or mark UNKNOWN when:
- two states' normalized two-asset variance signatures are indistinguishable within the frozen tolerance;
- a state is effectively unsupported, its covariance reaches the numerical floor persistently, or the transition matrix is degenerate/ill-conditioned under preregistered numerical checks;
- independent deterministic restarts do not reproduce materially consistent state signatures and transition structure after training-only alignment;
- a fit fails convergence or relies on regularization strongly enough to determine its state structure.

Before preregistration, define numerical tolerances for signature separation, covariance-floor activity, transition conditioning, and restart consistency from synthetic recovery and failure-injection tests. Do not estimate these tolerances by maximizing any trading or validation outcome. Report state occupancy, two-asset variance signature, transition matrix, convergence diagnostics, and restart dispersion for every fit.

### 10.5 Updated review disposition

The four review findings now have explicit working resolutions:
1. state descriptions use two-asset risk signatures rather than a potentially misleading scalar variance sum;
2. Binance Spot public candles are the proposed single canonical source, with strict final-candle and missing-data rules;
3. a 730-calendar-day rolling window and monthly UTC refit are the proposed deterministic schedule;
4. state support and failure gates are explicit, with remaining numerical tolerances assigned to synthetic/software-only calibration.

Still open before freeze: verification of the canonical source's actual candle contract; synthetic calibration of numerical tolerances and support floors; exact deterministic initialization/restart budget and convergence settings; and a complete machine-readable preregistration packet. No YATL market data, protected evidence, or performance outcomes were accessed. No model was fitted. No trading authority is granted.

**Current status:** WORKING DESIGN v0.2 — NOT FROZEN — NO PERFORMANCE AUTHORIZATION — DIAGNOSTIC ONLY.


## 11. Deterministic estimation defaults and synthetic verification plan — v0.3 proposal

This section proposes bounded numerical defaults and a software-only synthetic test plan. Values are provisional engineering parameters, not empirically optimized settings. They must pass the tests below before any preregistration; failure means revise the design version, not tune against market outcomes.

### 11.1 Deterministic EM/restart contract

For the fixed K=3 diagonal, zero-mean Gaussian HMM:

- Run at most 32 deterministic initializations per scheduled training window.
- Derive each PRNG seed from a stable cryptographic hash of (protocol version, canonical training-window end timestamp, restart index). Record the hash algorithm, seed, software/library versions, and numerical backend.
- Use a fixed, documented initialization routine. Initialize state variances from deterministic quantiles of the training-only per-asset squared standardized returns; initialize transition matrices from deterministic PRNG draws with a documented diagonal persistence bias, then normalize each row. Initial state probabilities are uniform. No validation/test observations may influence initialization.
- Use Baum-Welch / forward-backward EM only. Maximum 1,000 iterations per restart.
- Convergence requires relative log-likelihood improvement below 1e-8 for 10 consecutive iterations, plus finite parameters and a finite likelihood. A run reaching the iteration cap without satisfying the rule is NON_CONVERGED and is not eligible.
- Apply a per-asset covariance floor equal to 1e-4 times that asset's pooled training-window return variance. Record every floor activation; persistent floor activation in any state makes the fit inadmissible.
- Apply a transition-probability floor of 1e-6 before row normalization; record any floor activation. If the resulting transition matrix is numerically singular/ill-conditioned under the preregistered condition-number check, reject the fit.
- Select the highest training log-likelihood among converged admissible restarts. If top-ranked admissible restarts have materially different aligned state signatures or transition matrices within the predeclared likelihood tie band, reject the window as RESTART_UNSTABLE rather than choosing a convenient solution.

The values 32, 1,000, 1e-8, 10, 1e-4, and 1e-6 are starting defaults only. Their adequacy must be checked on synthetic recovery, weak-separation, and failure-injection cases. Any adjustment must be versioned and justified without looking at trading or evaluation outcomes.

### 11.2 Synthetic data families

Generate all synthetic sequences with recorded deterministic seeds and known latent states. Test at multiple sequence lengths, including shorter than the proposed 730-day window for unit-test speed and full-window-scale stress tests. The synthetic generator must be independent of YATL market outcomes.

Required families:
1. **Well-separated K=3 recovery:** three zero-mean diagonal Gaussian states with distinct two-asset variance pairs and persistent but non-degenerate transitions.
2. **K=2 misspecification check:** data generated by two states and fitted with the fixed K=3 reference; verify that unsupported/duplicate third states are rejected rather than presented as a real regime.
3. **Weakly separated states:** progressively reduce the distance between state variance pairs; measure when the model correctly changes from VALID to AMBIGUOUS/UNKNOWN.
4. **Mixed risk signatures:** states where BTC dispersion rises while ETH dispersion falls, ensuring the two-dimensional signature does not force a false scalar risk ranking.
5. **Rare/low-occupancy state:** reduce one state's occupancy below the support gates; verify rejection.
6. **Transition degeneracy:** near-absorbing, near-identical rows, and numerically ill-conditioned transition matrices; verify explicit failure.
7. **Numerical pathology:** near-zero variance, extreme but finite observations, non-finite inputs, and covariance-floor domination.
8. **Regime transition timing:** abrupt and gradual changes, with known transition timestamps, to quantify filter delay and avoid using future observations.
9. **Missing/corrupted feed:** dropped, duplicated, stale, out-of-order, non-final, and late-corrected candles; verify the input contract returns UNKNOWN and never silently forward-fills.
10. **Label permutation:** permute latent state labels and initialization order; verify training-only canonical identifiers and equivalent filtered probabilities after alignment.

### 11.3 Required acceptance criteria

Before any market-performance evaluation is considered, the software-only suite must demonstrate:

- deterministic replay across repeated runs in the pinned environment;
- prefix invariance: appending future observations does not change any previously emitted filtered posterior;
- no future-state information in the time-t posterior;
- correct rejection of missing, duplicated, stale, non-final, and invalid-price rows;
- recovery of clearly separated synthetic state signatures within preregistered tolerances;
- explicit AMBIGUOUS/UNKNOWN behavior as state separation weakens;
- rejection of unsupported states, covariance-floor domination, non-convergence, and degenerate transition structures;
- stable training-only label alignment under permutation;
- serialization/reload parity and immutable model-version metadata;
- measured filter recognition delay on synthetic transitions, reported descriptively rather than optimized against a desired trading result.

Thresholds for recovery error, posterior error, recognition delay, restart agreement, and transition conditioning must be calibrated and frozen using synthetic data only. Do not select thresholds to improve a market metric.

### 11.4 Scope boundary

This plan is for synthetic generator and software-test design only. It does not authorize downloading, reading, or fitting YATL market data; it does not authorize Development, Fresh OOS, crisis, forward, reserve, P10, or live execution work. No market-data test was run while writing this section.

**Current status:** WORKING DESIGN v0.3 PROPOSAL — NOT FROZEN — SYNTHETIC/SOFTWARE TEST PLAN ONLY — NO PERFORMANCE AUTHORIZATION.

## 12. Review of deterministic estimation contract — v0.4 clarification proposal

A focused design review of §11 found several places where the current wording is reproducible in intent but not yet executable as a deterministic contract. The following clarifications are proposed; all numeric thresholds remain provisional and require synthetic-only calibration.

### 12.1 Relative likelihood convergence

Define the relative improvement at EM iteration m as:

- d_m = (LL_m - LL_(m-1)) / max(1, abs(LL_(m-1)))

Convergence counting may advance only when d_m is finite, non-negative within a separately specified numerical monotonicity tolerance, and strictly below 1e-8. A material likelihood decrease, non-finite value, or invalid parameter update terminates that restart as NUMERICAL_FAILURE. The 10-consecutive-iteration counter resets whenever the condition is not met. The monotonicity tolerance and treatment of round-off-sized negative changes must be fixed for the pinned numerical backend before preregistration.

This removes ambiguity caused by dividing by a negative log-likelihood or by allowing a large negative change to satisfy a one-sided “below tolerance” comparison.

### 12.2 Explicit variance initialization mapping

For each asset a independently, calculate its pooled variance V_a on the training window only. Define standardized squared observations u_a,t = r_a,t² / V_a. For the three fixed states, initialize the asset-specific variance multipliers from the empirical quantiles of u_a at probability levels 1/6, 1/2, and 5/6, in that order; multiply each quantile by V_a to return to the asset's original return units.

Apply a fixed positive lower bound consistent with the declared covariance floor. If V_a is zero/non-finite, or the quantiles collapse so that the initial state variances are numerically indistinguishable under the preregistered tolerance, reject that initialization rather than silently perturbing it. The same quantile rule is applied independently to BTC and ETH; it does not impose a shared cross-asset risk ranking.

The quantile levels and collapse tolerance are provisional design choices and must be checked on synthetic recovery and weak-separation cases. If a later version uses a different initializer, it must receive a new protocol version.

### 12.3 Explicit transition initialization

Replace the phrase “documented diagonal persistence bias” with a fully specified parameterized construction. For each restart, initialize every transition row i with diagonal probability rho and each of the K-1 off-diagonal entries with (1-rho)/(K-1), before the declared probability-floor and normalization steps.

Use one fixed rho value for all restarts and all training windows under a protocol version. Its numeric value must be selected and frozen from synthetic-only tests; it must not vary by restart, market period, or observed outcome. The PRNG seed then governs only the predeclared randomized perturbation around this base matrix, if such perturbation is retained. If no perturbation is required, remove the PRNG draw for transitions and use the base matrix exactly, improving auditability.

### 12.4 Restart tie and agreement rule

Define the likelihood tie band as an absolute difference in training log-likelihood no greater than a predeclared epsilon_LL from the best admissible restart. Within that band, align states using the training-only canonicalization rule in §10.1, then compare:

- the maximum absolute difference across the six normalized variance-signature components (three states × two assets); and
- the maximum absolute difference across the nine transition-matrix entries after the same state permutation is applied to rows and columns.

If either difference exceeds its synthetic-calibrated tolerance for any pair of top-tied fits, classify the window RESTART_UNSTABLE. Do not select one fit by restart index or by its downstream outputs. Exact epsilon_LL and both agreement tolerances remain to be calibrated and frozen using synthetic data only.

### 12.5 Contract consistency checks

Before implementation approval, reconcile the following details in one machine-readable protocol packet:

- whether the random transition perturbation is retained or removed;
- exact rho, probability-floor ordering, and row-normalization sequence;
- covariance-floor application point in each M-step and the definition of “persistent” activation;
- numerical definition of transition conditioning and the matrix norm used;
- exact likelihood monotonicity tolerance and convergence counter behavior;
- exact serialization precision and deterministic-backend/version requirements.

These are specification gaps, not evidence of a model defect. No code was run, no market data was accessed, and no performance evaluation was performed.

**Current status:** WORKING DESIGN v0.4 CLARIFICATION PROPOSAL — NOT FROZEN — SYNTHETIC/SOFTWARE TEST PLAN ONLY — NO PERFORMANCE AUTHORIZATION.

## 13. Synthetic verification protocol — v0.5 testability review

Review of §11 identified that its ten synthetic families cover the main failure modes, but the acceptance language is not yet an executable test protocol. In particular, “recovery,” “weak separation,” “restart agreement,” and “filter delay” need explicit measurement definitions, replicate structure, and a rule preventing thresholds from being selected on the same synthetic cases used to report final acceptance.

### 13.1 Separate calibration from locked confirmation

Split synthetic scenarios by purpose before running any calibration:

- **Calibration suite:** used only to choose numerical tolerances and engineering thresholds. Record generator version, parameter grid, seeds, and every attempted threshold.
- **Locked confirmation suite:** a disjoint, pre-generated seed set and parameter grid, hidden from threshold selection until all thresholds and code versions are frozen. It tests whether the chosen settings generalize across the declared synthetic design envelope.
- **Adversarial suite:** boundary and failure-injection cases whose expected outcome is explicitly UNKNOWN/REJECT/FAILURE, not successful recovery.

Do not repeatedly adjust thresholds after inspecting locked-confirmation failures. Any such change creates a new protocol version and requires a newly generated locked suite. No market-derived distribution, YATL outcome, or protected dataset may be used to define any synthetic generator parameter.

### 13.2 Replicates, sequence lengths, and scenario manifest

For each stochastic generator configuration, use a predeclared seed list with at least 100 independent replicates in calibration and at least 100 disjoint replicates in locked confirmation. Record the exact seeds before execution. Include:

- short unit-test sequences for fast deterministic software checks;
- intermediate sequences to expose finite-sample and occupancy effects;
- full-window-scale sequences matching the proposed 730-calendar-day hourly fit window (subject to the exact valid-row convention);
- transition sequences with predeclared burn-in, stable segments, and transition locations.

The manifest must identify K, emission variance pairs, transition matrix, initial-state distribution, sequence length, burn-in, missingness/corruption injection, seed, expected status, and the metric family applicable to that case. These values must be synthetic design parameters, not copied from market estimates.

### 13.3 Operational definitions of recovery and rejection

For known-state synthetic cases, evaluate fitted states only after training-only alignment. Report separately:

1. **Parameter recovery:** per-state normalized variance-signature error and transition-matrix error after the permitted state permutation.
2. **Filtered state recovery:** time-indexed filtered posterior quality against the known latent state, using a proper probabilistic score and a classification metric only as a secondary summary.
3. **Occupancy recovery:** estimated effective occupancy versus generator occupancy.
4. **Admissibility behavior:** proportion of replicates accepted, marked AMBIGUOUS, or rejected, broken down by scenario.

For K=2 data fitted with K=3, do not require a particular duplicate-state identity. The required result is that the third state cannot be represented as a distinct, supported regime under the frozen separation/occupancy criteria; the fit must be rejected or explicitly marked unsupported/ambiguous. A nominally populated duplicate state must not pass solely because EM split one true state.

For weak-separation sweeps, report acceptance and ambiguity/rejection rates as a function of the known separation parameter. The expected behavior is a predeclared transition from recoverable to ambiguous/unsupported as separation falls, not a hand-picked single cutoff after viewing results.

### 13.4 Operational definitions for causal and robustness tests

- **Prefix invariance:** for each timestamp t in each test sequence, compare the filtered posterior computed from the prefix ending at t with the posterior at t from the full run using identical frozen parameters and initial filtering state. Require equality within a predeclared absolute/relative numerical tolerance.
- **Permutation invariance:** permute generator labels and initialization ordering; after training-only alignment, compare state signatures, transition matrices, and filtered posterior columns under the corresponding permutation.
- **Recognition delay:** define the transition timestamp from the generator; define detection only by a predeclared posterior/decision rule and persistence requirement. Report median, upper quantiles, and failure-to-detect rate. Do not optimize the detection rule for trading returns.
- **Feed corruption:** specify each injected defect's timestamp and expected invalidation interval. Assert that no output marked VALID is emitted for an affected sequence until the canonical input contract is restored and the model/filter state is rebuilt according to the frozen recovery rule.
- **Restart stability:** compare all admissible restarts within the frozen likelihood tie band after the same training-only alignment. Report the distribution of signature and transition differences, including rejected windows; do not report only the winning restart.

### 13.5 Acceptance report and threshold governance

The test report must include, for every scenario and sequence length: number of replicates; acceptance/ambiguity/rejection counts; parameter and posterior error distributions; occupancy; convergence and restart statistics; covariance/transition floor activity; prefix/permutation test results; and transition-delay distributions where applicable.

Before locked confirmation, freeze and version:
- parameter-recovery tolerances;
- posterior-score and prefix-invariance tolerances;
- occupancy/separation and duplicate-state rules;
- restart likelihood tie band and agreement tolerances;
- transition-conditioning rule and matrix norm;
- recognition-delay reporting rule;
- numerical failure and data-invalidation expectations.

A threshold is acceptable only if it is justified by the calibration suite and then passes the locked confirmation suite at the predeclared rates. Exact numeric acceptance rates and error bounds remain open until the synthetic design envelope and risk of false acceptance/rejection are documented. Do not invent a universal pass percentage without that rationale.

### 13.6 Disposition and next bounded step

The ten test families in §11 remain the required coverage set. This section makes their verification auditable but does not claim any test has been implemented or passed. The next permitted step is to draft a machine-readable synthetic scenario manifest and test-case matrix, then review it as design documentation. Only after that review may a separate software-only implementation proposal be considered under the execution-mode governance.

No generator was run, no model was fitted, no market data was accessed, and no performance or protected-data evaluation was performed.

**Current status:** WORKING DESIGN v0.5 TEST-PROTOCOL PROPOSAL — NOT FROZEN — DESIGN DOCUMENTATION ONLY — NO PERFORMANCE AUTHORIZATION.


## 14. Machine-readable synthetic scenario manifest — v0.1

The companion file `RIE-CAND-0028-SYNTHETIC-SCENARIO-MANIFEST-v0.1.json` now records the proposed synthetic scenario matrix in machine-readable form. It is part of this working PR branch and is not merged into `main`.

### 14.1 Coverage and expected dispositions

The manifest enumerates ten scenario families:

1. well-separated K=3 parameter recovery;
2. K=2-generated data fitted with K=3, requiring unsupported/duplicate-state rejection;
3. weak-separation sweep with acceptance/ambiguity/rejection tracked across a predeclared separation grid;
4. mixed BTC/ETH risk signatures without scalar forced ordering;
5. rare/low-occupancy state support;
6. transition-matrix degeneracy;
7. numerical pathology and covariance-floor domination;
8. abrupt/gradual regime transitions and causal filter delay;
9. missing, duplicated, stale, non-final, out-of-order, and late-corrected feed cases;
10. label permutation and restart stability.

Five cross-cutting cases specify prefix invariance, deterministic replay, training-only canonicalization, serialization parity, and no-lookahead. Every scenario includes expected status/disposition and applicable metrics; adversarial fixtures have explicit fixed seed identifiers.

### 14.2 Proposed seed namespaces and sequence lengths

For future stochastic synthetic execution, the manifest proposes 100 calibration replicates per configuration using integer seeds 100001–100100, and 100 disjoint locked-confirmation replicates using 200001–200100. Suite/scenario/configuration namespaces must be domain-separated so streams cannot collide. Adversarial fixtures use their individually recorded fixed seeds and versioned fixture hashes.

Proposed sequence lengths are 240 hours (short), 8,760 hours (intermediate), and 17,520 hours (730-day scale). These are synthetic design inputs, not observations or estimates from market data. The manifest records example variance/transition configurations for test coverage; their adequacy and full design envelope remain subject to review before freeze.

### 14.3 Freeze and execution boundary

The JSON records required report fields, unresolved thresholds, and freeze gates. In particular, calibration seeds must not be reused as locked-confirmation evidence; thresholds, code, manifest hash, and confirmation namespace must be frozen before confirmation. Any post-confirmation threshold change requires a new protocol version and a new locked suite.

**No synthetic generator was executed, no HMM was fitted, no software test was run, and no market or protected data was accessed while preparing this manifest.** This is documentation only and grants no performance, Development, OOS, P10, or live authorization.

**Current status:** WORKING DESIGN v0.6 MANIFEST PROPOSAL — NOT FROZEN — NOT EXECUTED — NO PERFORMANCE AUTHORIZATION.


## 15. Causal filtering and monthly refit handoff — v0.7 design clarification

Review of the v0.6 design found one material implementation gap: the model contract specifies filtered probabilities and monthly parameter refits, but does not yet fully define the prior distribution, the exact forward recursion, or how the filter state is handed from a newly fitted model into the next live observation. These choices must be deterministic and must not use smoothed probabilities.

### 15.1 Proposed forward-filter equation

For the fixed three-state model, let:

- \\(A_{ij}=P(z_t=j\\mid z_{t-1}=i)\\) be the fitted row-stochastic transition matrix;
- \\(v_{j,BTC}\\) and \\(v_{j,ETH}\\) be the state-specific diagonal emission variances;
- \\(x_t=(r_{BTC,t},r_{ETH,t})\\) be the synchronized decimal log-return observation;
- \\(\\alpha_t(j)=P(z_t=j\\mid x_{1:t},\\theta)\\) be the filtered posterior under the currently frozen parameter set \\(\\theta\\).

For each valid observation, calculate the predictive state probability:

\\[
q_t(j)=\\sum_{i=1}^{3}\\alpha_{t-1}(i)A_{ij}.
\\]

The zero-mean diagonal-Gaussian log emission is:

\\[
\\ell_t(j)=-\\log(2\\pi)-\\frac{1}{2}
\\left[
\\log(v_{j,BTC})+\\log(v_{j,ETH})
+\\frac{r_{BTC,t}^{2}}{v_{j,BTC}}
+\\frac{r_{ETH,t}^{2}}{v_{j,ETH}}
\\right].
\\]

Then normalize in log space:

\\[
\\log w_t(j)=\\log q_t(j)+\\ell_t(j),
\\qquad
\\alpha_t(j)=\\exp\\left(\\log w_t(j)-\\operatorname{LSE}_{k=1}^{3}(\\log w_t(k))\\right).
\\]

Implementation must use a deterministic log-sum-exp routine and reject non-finite intermediate values. It must not substitute a smoothed posterior, use observations after t, or silently clip invalid inputs. The equations define the intended recursion; numeric tolerances and backend/serialization details remain subject to the freeze packet in §12.5.

### 15.2 Proposed deterministic initial prior

At the beginning of each scheduled rolling training window, initialize the pre-observation state prior from the unique stationary distribution of the fitted transition matrix:

\\[
\\pi=\\pi A,\\qquad \\sum_{j=1}^{3}\\pi_j=1,\\qquad \\pi_j\\geq0.
\\]

Compute this distribution using a deterministic, documented numerical procedure. Verify the residual and normalization against tolerances calibrated on synthetic data. If a unique admissible stationary distribution cannot be established, classify the fit as MODEL_FAILURE/ inadmissible; do not silently fall back to a uniform prior or select a solution by implementation-dependent ordering.

This is a working proposal, not a frozen choice. The exact solver, residual tolerance, and failure status must be added to the machine-readable contract before implementation approval.

### 15.3 Proposed monthly refit handoff

At each scheduled UTC monthly refit cutoff T:

1. Select only finalized, synchronized, valid return observations inside the declared trailing 730-calendar-day training window. The exact timestamp inclusion convention at both boundaries must be frozen alongside the candle timestamp contract.
2. Fit the new parameter set using only that window and the deterministic EM/restart rules in §§11–12.
3. Establish the new model's stationary prior as in §15.2.
4. Re-run the forward filter from the first observation in that training window through its final observation, using the newly fitted but now fixed parameter set. This produces the posterior at the final training observation.
5. Publish only the endpoint posterior as the current refit handoff state. Do not publish the re-filtered historical path as if it had been generated in real time under parameters that were not yet known at those historical timestamps.
6. Apply the next finalized observation strictly after T using the ordinary forward recursion in §15.1. Keep the fitted parameters and filter state frozen between scheduled refits.

The endpoint posterior is filtered through the last available training observation; it is not a backward-smoothed estimate. This handoff makes the parameter update and state update reproducible while keeping the current output dependent only on data available by the refit cutoff.

### 15.4 Invalid feed and state recovery

A missing, duplicate, stale, non-final, out-of-order, non-finite, or late-corrected observation must not be skipped as though the series were contiguous. Emit UNKNOWN for the affected interval and invalidate the affected filter state. Resume VALID output only after the canonical input sequence has been restored and the active model's filter has been deterministically rebuilt from the required replay boundary under the frozen recovery policy. The exact replay boundary and correction-retention policy remain to be frozen; no forward-fill or silent candle substitution is permitted.

### 15.5 Required synthetic checks before freeze

The existing manifest should be extended in a later reviewed revision to cover:

- stationary-prior determinism, residual checks, and failure on non-unique/invalid solutions;
- forward-filter equality against an independent reference implementation on fixed synthetic sequences;
- exact monthly refit handoff parity, including the endpoint posterior;
- proof that no post-cutoff observation changes the refit endpoint output;
- proof that re-filtered historical diagnostics are not exposed as real-time historical decisions;
- invalid-feed invalidation and deterministic replay after restoration;
- serialization/restart parity of the complete filter state, not only fitted parameters.

No synthetic generator, HMM fit, software test, market-data request, or performance evaluation was run while preparing this clarification.

**Current status:** WORKING DESIGN v0.7 CAUSAL-FILTER/HANDOFF PROPOSAL — NOT FROZEN — NOT IMPLEMENTED — NO PERFORMANCE AUTHORIZATION.
