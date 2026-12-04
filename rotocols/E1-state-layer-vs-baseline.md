# E1 — State-Layer Model vs Baseline Reaction-Network Model

**Status: PROTOCOL ONLY. No data. Ethics not yet approved.**

## Claim in Plain Language
An expanded state-layer model predicts measured intermediates or products better than a simpler baseline model.

## Formal Prediction
Held-out predictive error (expanded) < held-out predictive error (baseline), after penalized model comparison, on preregistered outcomes.

## Falsification Threshold — Decided in Advance
If expanded model does NOT improve held-out prediction by the preregistered margin, OR if improvement disappears under penalized comparison / cross-validation, the MMM expansion is NOT retained for that system.

## Design
Baseline vs expanded comparison. Held-out test set. Penalized comparison (AIC / BIC / cross-validation as preregistered). No post-hoc outcome switching.

## Apparatus / Materials
System-specific: validated analytical method, calibrated instruments, reference standards, documented reagents / samples, full metadata.

## Step-by-Step Procedure
1. Preregister system, states, transitions, outcomes, analysis.
2. Define M(n), F(n), u(n), theta, E(n) in writing.
3. Collect data with controls, replicates, randomization.
4. Fit baseline and expanded models on training data only.
5. Evaluate on held-out data.
6. Report all outcomes, including nulls.
7. Archive raw data + code.

## Sample Size + Power
Preregister N, replicates, effect size of interest, power calculation. No data collected yet — sample size is system-specific and must be justified before collection.

## Blinding
Blind analysis where feasible. Analyst blinded to group / model identity during primary analysis if possible. State blinding limits explicitly.

## Frozen Analysis Plan
Outcomes, metrics, comparison method, thresholds, and exclusion rules are frozen before unblinding / analysis. Any deviation is logged as exploratory, not confirmatory.

## Confounds
Environment, instrument drift, batch, concentration, mixing, temperature, catalyst state, detection limits.

## Data Availability
Raw data, metadata, code, and preregistration will be made public on completion. Currently: no data.

## Ethics / Safety
Follow institutional chemical safety, waste, and ethics rules. No human / animal work without approval.

**Verse:** 1 Corinthians 10:31 | Philippians 2:13
