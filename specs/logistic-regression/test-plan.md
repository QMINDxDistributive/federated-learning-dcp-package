# Logistic Regression Test Plan

| Field | Value |
|---|---|
| Owner | Theo, TODO: second team member (OQ1) |
| Status | In review |
| Last updated | 2026-11-29 |
| Related | [summary.md](summary.md), [implementation-plan.md](implementation-plan.md), [shared test plan](../shared/test-plan.md) |

> This plan lists only tests of logistic regression's maths, payloads, and settings. Tests of
> behavior shared with the other track (DCP, validation, failure handling, saved results, data
> locality, the model envelope) are in the [shared test plan](../shared/test-plan.md) and are
> run here with the inputs in [Running the shared tests](#running-the-shared-tests).
>
> Each test references the requirement IDs it covers and the method it applies to.
> Thresholds marked **Proposed** need agreement.

Test case format: `ID | method | description | requirement IDs | expected result | status`

## Running the shared tests

Every [shared test](../shared/test-plan.md) runs for both methods. What logistic regression
supplies:

| Item | Value |
|---|---|
| Fixtures | Synthetic 3-site and 4-site splits with a fixed seed. BRFSS sample states for DCP runs. Fed-Heart-Disease for quality checks |
| Result schema (S-L1, S-L4) | Shared result identity fields and the strict per-stage keys in the [data flow table](implementation-plan.md#data-flow). Array lengths depend only on d |
| S-E1 tolerance | Newton: 1e-6 against the local runner. FedAvg: set per dataset after the first runs |
| S-P1 | Lower `minParticipants` and drop sites after round 0. A site still missing after round-0 retries stops the run |
| S-C2 | A different `method` or any changed hyperparameter counts as changed settings |
| S-V2 | Uses `learningRate` with `method: "newton"` and `damping` with `method: "fedavg"` |
| S-V8 and round 0 | The coordinator rejects mismatched feature metadata before dispatch and names the site |

## Test datasets

From Mohsan's dataset candidates sheet (Drive › Research › Datasets, 2026-11-08), using
only what fits binary logistic regression. Dataset choice is still OQ5 (shared), so this
list is the LR track's proposal. The arthritis and psoriasis sets are included so tests see
data shaped like the real use case (small sites, rare outcomes, many features), even though
the package itself does not depend on the disease.

| Dataset | Use | Sites | Target |
|---|---|---|---|
| Synthetic (generated in tests, fixed seed) | Unit and exactness tests | Any split | Known β |
| FLamby Fed-Heart-Disease | Main debug set; published federated baseline | 4 natural hospitals (303 / 261 / 46 / 130) | Heart disease, binary |
| UCI Dermatology | Disease-flavoured debug | 3 to 5 by Dirichlet label skew (α = 0.5) | Psoriasis vs rest (binarized from 6 classes) |
| Diabetes 130-US Hospitals | Scale, bundled in repo | 3 to 6 by admission source or specialty | 30-day readmission, binary |
| NHANES (arthritis type 2011–2018; psoriasis 2003–06, 2009–14) | Arthritis-flavoured, large; rare-outcome case | 4 to 5 by survey cycle | Self-reported RA or psoriasis, binary (psoriasis about 3% positive). PsA alone is too rare. Fetch-and-preprocess script, not bundled |
| Zenodo RA bDMARD response | Smoke test shaped like the real question (biologic response) | 1 to 2 (154 patients, too small to split further) | Remission at 6 months (EULAR, DAS28-ESR), binary. Licence to confirm before use |
| PsA Clinical Lipidomics (Mendeley) | High-dimensional case: more features than patients | 2 to 3 batch groups (about 25 to 50 subjects each) | PsA vs healthy control, binary. 292 features, so every site is smaller than either method's payload (Newton about 43,000 numbers, FedAvg 295). Check batch vs label confounding first. Authors say it is not for biological conclusions |

The Switzerland site in Fed-Heart-Disease (46 rows) is the natural small-site case for
`minSiteRows` and privacy tests. It is below the Newton `minSiteRows: "auto"` limit (121 at
d = 14), so runs on public test data set `siteSizeCheck: "warn"`.

## Tolerances

Floating-point results differ between devices, so no test compares floats exactly.
**Proposed:** coefficient comparisons use max absolute difference; exactness tests 1e-8,
Newton vs centralized 1e-6, FedAvg vs centralized reported, with a pass threshold set per
dataset after the first runs.

## Unit tests

| ID | Method | Description | Req | Expected |
|---|---|---|---|---|
| LR-U1 | Both | Sigmoid stays finite and correct for z = ±1000, 0, ±1e-10 | R1 | No NaN/Infinity. σ(0) = 0.5 |
| LR-U2 | Both | Log loss is stable when p rounds to 0 or 1 | R1 | Finite value |
| LR-U3 | Newton | Cholesky solve matches a known 3×3 and a random 20×20 SPD system | R1 | Residual < 1e-10 |
| LR-U4 | Newton | Cholesky on a non-SPD matrix throws a clear error | R1 | Error names the problem |
| LR-U5 | Both | `siteStats` returns correct n, mean, centered sum of squares M2, and class counts on a hand-made 4-row table | R6 | Exact |
| LR-U6 | Both | Coordinator μ, σ match a stable pooled calculation, including values `1e12` and `1e12 + 1` split across sites | R1 | Within 1e-12 |
| LR-U7 | Both | Unstandardize: predictions with exported raw-scale coefficients equal predictions with standardized coefficients on standardized inputs | R5 | Within 1e-12 |

Model save and load, and the dependency-free `predictProba` snippet, are covered by
[S-U1 to S-U4](../shared/test-plan.md#unit-tests).

## Integration tests

Run every round in one process with a local runner that calls the same work function
without DCP (see [implementation plan](implementation-plan.md#modules-and-responsibilities)).

| ID | Method | Description | Req | Expected |
|---|---|---|---|---|
| LR-I1 | Both | Full run on a synthetic 3-site split converges | R1, R4 | `converged: true`, model returned |
| LR-I3 | Both | Resume from a checkpoint at round 3 and immediately before rejecting a Newton candidate. Compare the fitted payload against the uninterrupted run | R9 | Numeric fields match within 1e-12 |

Determinism is [S-I2](../shared/test-plan.md#integration-tests). Differing feature names or order is
[S-V8](../shared/test-plan.md#invalid-input-tests).

## DCP end-to-end tests

These need the shared DCP loop (S3 in the [shared work breakdown](../shared/implementation-plan.md#work-breakdown)), which may arrive in v0.2 (OQ13). Until then, the integration tests with the local runner are the main check.

| ID | Method | Description | Req | Expected |
|---|---|---|---|---|
| LR-E3 | Both | Use the [S-E2](../shared/test-plan.md#dcp-end-to-end-tests) timings to compare Newton and FedAvg end to end | R3 | Numbers recorded for both methods. Feeds the [0002](../decisions/0002-newton-default-method.md) review |

Fed-Heart-Disease on 4 workers, one per site, is the LR run of
[S-E1](../shared/test-plan.md#dcp-end-to-end-tests) for each method. Placement on the right compute group
is [S-E3](../shared/test-plan.md#dcp-end-to-end-tests).

LR-E3 is the most important early measurement: it checks the Newton-style default
([0002](../decisions/0002-newton-default-method.md)). If FedAvg turns out faster end to end, revisit that decision.

## Invalid-input tests

All must fail **before any training round is deployed**, with an error naming the problem.

| ID | Method | Description | Req |
|---|---|---|---|
| LR-V2 | Newton | `learningRate` passed with `method: "newton"` | LR-R3 |
| LR-V3 | FedAvg | `damping` passed with `method: "fedavg"` | LR-R3 |
| LR-V4 | Newton | `l2: 0` with Newton | R2 |
| LR-V5 | Both | Out-of-range values: negative `l2`, `maxRounds: 0`, `minParticipants` > K | R2 |
| LR-V10 | Both | Constant feature across all sites with standardization enabled (σ = 0) | R6 |
| LR-V11 | Both | Site below `minSiteRows` with `siteSizeCheck: "error"` (the default) | R6 |
| LR-V12 | Both | `classWeight` with an unknown string, a missing class, or a weight ≤ 0 | R2, LR-R3 |

Unknown keys, non-numeric values, missing values, bad labels, and single-class sites are
[S-V1, S-V4 to S-V7](../shared/test-plan.md#invalid-input-tests).

## Partial-participation tests

Use a local runner that can drop a chosen site in a chosen round.

| ID | Method | Description | Req | Expected |
|---|---|---|---|---|
| LR-P1 | FedAvg | One of 4 sites missing in round 2 only; `minParticipants: 3` | R8 | Completes. Round 2 averages 3 sites. Participation recorded |
| LR-P2a | Both | One of 4 sites is still missing from round 0 after all retries; `minParticipants: 3` | R8 | The run stops with an error naming the site and returns no model. [Round 0](implementation-plan.md#federated-standardization-round-0) needs every planned site |
| LR-P2b | FedAvg | All 4 sites participate in round 0, but one site is missing from every update round; `minParticipants: 3` | R8 | Completes. Matches a three-site update run with the same four-site preprocessing, class weights, and N |
| LR-P3 | Newton | One site missing in round 2, returns after a retry | R8 | Result identical to a run with no dropout |
| LR-P4 | Newton | One site missing in round 2 after all retries, `minParticipants` = 3 | R8 | Completes. Round 2 marked `partial`. Do not compare losses or infer convergence when the contributor set changes. Report the final gap to pooled |
| LR-P6 | Both | Site returns a result of the wrong length for its method, or a changed n_k | R8 | Treated as a failed site, logged. (NaN is [S-P2](../shared/test-plan.md#partial-participation-tests)) |

Falling below `minParticipants` is [S-P1](../shared/test-plan.md#partial-participation-tests).

## Failed-job recovery tests

| ID | Method | Description | Req | Expected |
|---|---|---|---|---|
| LR-C3 | Both | Resume from a checkpoint written after the final round | R9 | Returns the model with no new jobs |

Resuming mid-round and resuming with changed settings are
[S-C1 and S-C2](../shared/test-plan.md#failed-job-recovery-tests).

## Model-quality checks

Baseline: centralized logistic regression on the pooled data with the same λ (scikit-learn
`LogisticRegression(C = 1/λ)` on standardized features, or our own centralized Newton).

| ID | Method | Description | Req | Pass (Proposed) |
|---|---|---|---|---|
| LR-Q1 | Newton | Synthetic IID and non-IID splits: federated vs centralized coefficients | LR-R1 | Max abs difference < 1e-6 |
| LR-Q2 | Newton | Fed-Heart-Disease, 4 natural sites, vs centralized | LR-R1 | Max abs difference < 1e-6 |
| LR-Q3 | FedAvg | Fed-Heart-Disease vs centralized | R1 | AUC within 0.01 of centralized. Coefficient gap reported |
| LR-Q4 | FedAvg | Dermatology with label skew α = 0.5 vs α = 100 (near IID) | R1 | Report gap growth with skew. Check whether `proximalMu` > 0 narrows it |
| LR-Q5 | Both | Diabetes 130 split by admission source: AUC and log loss per site and overall, with 95% bootstrap intervals | R1 | Reported. Federated AUC not below best single-site model |
| LR-Q6 | Both | Rounds to converge for each method on each dataset | R1 | Reported. Checks [0002](../decisions/0002-newton-default-method.md) |
| LR-Q7 | Both | Compare against the FLamby published Fed-Heart-Disease result | R1 | Within the FLamby reported range. TODO: record the exact figure and metric |
| LR-Q8 | Both | NHANES split by survey cycle (rare outcome), with and without `classWeight: "balanced"` | R1 | Reported: AUC, positive-class recall, precision, specificity, Brier score and per-cycle metrics |
| LR-Q9 | Both | Zenodo RA remission, 1 site vs 2 sites | R1 | Runs end to end. Newton 2-site result equals the 1-site result within 1e-6 |
| LR-Q10 | Both | PsA Lipidomics batch split with `siteSizeCheck: "warn"` | R1 | Reported: rounds, payload size and time per round for each method |

Report per-site metrics and confidence intervals, not a single accuracy number (from the
clinical research: regulators expect this).

## Data-locality checks

| ID | Method | Description | Req | Expected |
|---|---|---|---|---|
| LR-L2 | Both | Compare result dimensions at n_k = 50 and 5000 | R6 | Same keys and scalar count. Record bytes separately because JSON number widths vary |
| LR-L3 | Both | Checkpoints contain only aggregates | R6, R9 | Schema check passes |

Result schema and checks for row contents in remote DCP traffic are
[S-L1 and S-L2](../shared/test-plan.md#data-locality-checks).

## Newton-style training tests

- [ ] LR-N1: g_k and H_k on a 5-row hand-computed example match expected values (exact to 1e-12)
- [ ] LR-N2: Σ_k g_k and Σ_k H_k over any split equal g and H on the pooled data (aggregation is exact)
- [ ] LR-N3: λ is added once at the coordinator. Splitting the same data into 1, 2 or 10 sites gives the same β
- [ ] LR-N4: The intercept is unpenalized; with `fitIntercept: false` all coefficients are penalized
- [ ] LR-N5: Converges in ≤ 10 rounds on Fed-Heart-Disease with default hyperparameters (Proposed)
- [ ] LR-N6: A forced bad step from initial damping 0 is rejected; damping becomes positive and retry uses the last accepted reference
- [ ] LR-N7: A one-update or final rejected-step run returns the accepted coefficients and objective evaluated at those coefficients. A capped run outside tolerance has `converged: false`
- [ ] LR-N8: Near-separable data with small λ stays finite

## FedAvg tests

- [ ] LR-F1: One round with `localEpochs` = 1, full batch, equals one gradient descent step on the pooled objective (FedSGD equivalence)
- [ ] LR-F2: Weighted average uses n_k. Sites of 10 and 1000 rows weight 10:1000
- [ ] LR-F3: Local objective uses λ/(2N), so the weighted objective equals L(β)/N (checked numerically)
- [ ] LR-F4: `proximalMu` = 0 gives identical results to code without the proximal term
- [ ] LR-F5: Mini-batch mode with a fixed `seed` is reproducible
- [ ] LR-F6: Unequal site sizes (Fed-Heart-Disease: 303 vs 46) converge, and the gap to pooled is reported
- [ ] LR-F7: At the update limit, final loss is evaluated at the exported FedAvg coefficients and recorded with contributor IDs
- [ ] LR-F8: A `learningRate` high enough to give a non-finite result stops the run with an error that names the site and says to lower `learningRate`. No retry, no model

## Method selection tests

- [ ] LR-M1: `method: "auto"` picks Newton at `maxNewtonFeatures` features and FedAvg at one more. The model records the resolved method
- [ ] LR-M2: An explicit `"newton"` or `"fedavg"` is never switched
- [ ] LR-M3: With `"auto"`, a hyperparameter for the method not chosen is rejected before dispatch (LR-R3)

## Class weight tests

- [ ] LR-W1: `classWeight: null` and `{ "0": 1, "1": 1 }` give identical models
- [ ] LR-W2: Integer weights equal row duplication: weight 2 on class 1 gives the same β as duplicating every class-1 row (Newton, within 1e-8)
- [ ] LR-W3: `"balanced"` uses global class counts from round 0. Newton gives the same β for 1, 2 or 10 sites, including splits where class balance differs by site
- [ ] LR-W4: `"balanced"` matches scikit-learn `class_weight="balanced"` on the pooled data (Newton, within 1e-6)
- [ ] LR-W5: FedAvg with `"balanced"` sends the same global weights to every site (checked in slice arguments)
- [ ] LR-W6: The exported model records `training.classWeights`

## Site size tests

- [ ] LR-S1: `minSiteRows: "auto"` resolves to 121 (Newton) and 50 (FedAvg) at d = 14
- [ ] LR-S2: Fed-Heart-Disease with `siteSizeCheck: "warn"`: Switzerland (46 rows) logs a warning naming the site, and training completes
- [ ] LR-S3: PsA Lipidomics with the default `siteSizeCheck: "error"` stops in round 0 for both methods, with an error naming each small site and the limit

## Site shift tests

- [ ] LR-H1: Synthetic 4-site split with one feature converted from mg/dL to mmol/L (÷ 38.67) at one site: round 0 warns, naming that site, the feature, and both means. Training still runs
- [ ] LR-H2: IID synthetic split: no site shift warnings
- [ ] LR-H3: A feature that is constant at one site (e.g. all 0) is flagged at that site
- [ ] LR-H4: `siteShiftWarning: null` turns the site shift check off; the exported model's `training.warnings` contains no site shift warnings
- [ ] LR-H5: Warnings raised in round 0 appear in the exported model's `training.warnings`
- [ ] LR-H6: Fed-Heart-Disease (4 natural sites): record which warnings fire, if any. Informational, used to tune the default threshold

## Pass/fail criteria

**Proposed.** The track is done when:

- **Local gate:** apply the [shared local gate](../shared/test-plan.md#passfail-criteria)
  and run the applicable LR unit, integration, invalid-input, partial-participation,
  recovery, class weight, site size, site shift and method selection tests for both methods.
- **DCP gate:** apply the shared remote gate to both methods and record LR-E3 timings.
- **Newton-style:** LR-Q1 and LR-Q2 pass (equal to pooled within 1e-6).
- **FedAvg:** LR-Q3 passes, and the LR-Q4 and LR-Q6 results are written up to confirm or
  revisit the Newton-style default ([0002](../decisions/0002-newton-default-method.md)).
