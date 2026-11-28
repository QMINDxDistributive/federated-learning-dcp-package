# Feedback: Logistic Regression Spec

| Field | Value |
|---|---|
| Reviewer | Henrique |
| Specs reviewed | [summary](../logistic-regression/summary.md), [implementation plan](../logistic-regression/implementation-plan.md), [test plan](../logistic-regression/test-plan.md) |
| Date | 2026-11-28 |

## Worries and suggestions

1. **FedAvg defaults may not converge.** In a quick synthetic test (4 non-IID sites sized like
   Fed-Heart-Disease, 13 features), `learningRate` 0.1 with 5 local epochs never converged
   within 100 rounds. `learningRate` 1.0 converged in 29 to 65 rounds. Suggest raising the
   default to 1.0 and confirming on real data once FedAvg is built.
2. **Mini-batch mode has no seed.** LR-F5 needs a fixed seed, but there is no `seed`
   hyperparameter. Suggest adding one (FedAvg only, default 0).
3. **A too-high learning rate looks like missing sites.** Every site returns NaN, so the run
   retries and blames "missing" sites. Suggest a separate error that says to lower
   `learningRate`.
4. **`roundTimeoutMs` has no single value.** The shared plan leaves it TODO, `src/runners/dcp.js` uses
   60 s, and `src/lr/hyperparameters.js` uses 5 minutes. We should pick one.

## Question for Distributive

- Is there a time limit per slice? FedAvg runs several local epochs in one slice, so a large
  site could take much longer than a Newton slice.
