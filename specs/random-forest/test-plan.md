# Random Forest Test Plan

| Field | Value |
|---|---|
| Owner | Nate, Mohsan, Ivan |
| Status | Draft |
| Last updated | 2026-11-29 |
| Related | [Summary](summary.md), [implementation plan](implementation-plan.md), [shared test plan](../shared/test-plan.md) |

> This plan lists only tests of random forest's training, trees, voting, and payloads, plus any
> random-forest condition on a shared test. Tests of behavior shared with the other track (DCP,
> validation, failure handling, saved results, data locality, the model envelope) are in the
> [shared test plan](../shared/test-plan.md) and are run here with the inputs in
> [Running the shared tests](#running-the-shared-tests).
>
> RF-T5 is the random forest run of [S-E1 and S-E3](../shared/test-plan.md#dcp-end-to-end-tests).
> RF-T7 is the random forest run of [S-C1 to S-C3](../shared/test-plan.md#failed-job-recovery-tests).
> Their IDs are kept so earlier references still resolve.

## Running the shared tests

Every [shared test](../shared/test-plan.md) runs for random forest. What this track supplies:

| Item | Value |
|---|---|
| Fixtures | Seeded synthetic datasets with unequal site sizes and skewed labels. BRFSS sample states for DCP runs |
| Result schema (S-L1, S-L4) | Shared result identity fields, plus ordered feature names and the tree batch |
| S-E1 (RF-T5) | Each successful site returns one batch. Predictions match between the local runner and DCP |
| S-P1 | `minParticipants` defaults to 2. See also RF-T6 |
| S-C1 to S-C3 (RF-T7) | The saved unit is one site's tree batch. Identical inputs reuse it. A changed seed or setting prevents reuse |
| S-V4 to S-V7 and S-V9 | An invalid file produces no batch for that site and stops the run; other sites may already have a saved batch |

## Functional and integration tests

| ID | Test | Requirements | Pass condition |
|---|---|---|---|
| RF-T1 | Train twice on the same seeded fixture. | R1, R2 | Identical batches (the RF case of [S-I2](../shared/test-plan.md#integration-tests)). Each batch holds `nTrees` trees. Every split uses a valid feature and a finite threshold. No tree is deeper than `maxDepth`. A controlled local fixture verifies leaf sizes from known bootstrap multiplicities. Split fixtures cover extreme finite values, adjacent floats, and order-independent gain ties. |
| RF-T2 | Include a tied vote, and trees from several sites. | R1, R4 | A tied vote predicts class `0`. Trees are ordered by site, then tree index, with correct metadata. Predictions match a hand-computed vote. |
| RF-T3 | Try random forest settings and site conditions that must fail before dispatch. | R2 | Each of these fails before dispatch with an error that names it: `nTrees`, `maxDepth`, or `minSamplesLeaf` out of range; `maxFeatures` that is not `"sqrt"` or an integer in 1 to the feature count; `minParticipants` outside 2 to K; a site with fewer rows than `minSamplesLeaf`; duplicate per-tree starting states (seed 42, `site_12501` tree 0 and `site_951` tree 7 despite distinct site hashes). |
| RF-T4 | Reload the forest JSON and predict. Try malformed trees. | R4, R5 | Predictions match before and after export. Reject empty forests, duplicate or missing tree indexes, mismatched site IDs, invalid child indexes, cycles, unreachable nodes, shared children, invalid features, non-finite thresholds, and invalid leaf labels. The shared [S-U1 to S-U4](../shared/test-plan.md#unit-tests) also pass. |

## Failure recovery and data locality

| ID | Test | Requirements | Pass condition |
|---|---|---|---|
| RF-T6 | Plan at least three sites. Drop sites until exactly `minParticipants` remain. | R8 | The forest holds the trees of the successful sites only, and its tree count is the number of successful sites times `nTrees`. The missing sites are in `training.participation`. (The stop-below-minimum case is [S-P1](../shared/test-plan.md#partial-participation-tests).) |
| RF-T8 | Inspect results, saved batches, logs, and exports for bootstrap data. | R6 | None of them contains bootstrap indexes or multiplicities, in addition to the row checks in [S-L1 to S-L4](../shared/test-plan.md#data-locality-checks). |

## Model quality and payload checks

| ID | Test | Requirements | Pass condition |
|---|---|---|---|
| RF-T9 | Compare combined, pooled, and site-only forests on one holdout. Include unequal site sizes and skewed labels. Use comparable total tree budgets and the same tree algorithm for the combined and pooled models. Fix the split before training. Evaluate per site and overall with confidence intervals and record undefined site AUC for single-class holdouts. | R1 | Report ROC AUC from vote fractions and accuracy from class predictions. Record split, seed, model size, and the predicted and actual class balance. Fix the pooled reference fixture locally before deployment; the DCP evaluation does not collect training rows from sites. Meet the agreed quality threshold. |
| RF-T10 | Measure worker runtime, result bytes and full-model size at default and candidate upper limits, including a 3,000-row site with 100 trees and a small leaf size. Record DCP queue time separately using [S-E2](../shared/test-plan.md#dcp-end-to-end-tests). | R2, R3, R5 | Runs fit the agreed budgets. Settings outside those limits fail before dispatch. |
| RF-T11 | Compare equal-site voting against sample-size row-weighted voting on heterogeneous site distributions. | R1, R2 | Report ROC AUC and accuracy for both rules next to the pooled baseline, per site and overall, on the same holdout using the same fitted site batches. Re-score with weights from pinned snapshot row counts. The results feed the weighting decision in OQ-RF1. Neither rule is assumed to win. |

The showcase BRFSS split is a candidate for RF-T9. [Showcase plan](https://docs.google.com/document/d/181NJW-Uq353eHQrRfpFzJeYJSchxmJzSlqJQ2lfOs1c/edit?tab=t.0)

## Pass/fail criteria

- **Shared tests:** apply the [shared gate](../shared/test-plan.md#passfail-criteria) for the release being checked.
- **Local gate:** RF-T1 through RF-T4 pass.
- **DCP release sign-off:** the shared remote gate passes with RF fixtures. RF-T9 meets the agreed quality thresholds (OQ-RF4), and RF-T10 meets the runtime and size limits (OQ-RF5). RF-T11 supplies evidence for the voting decision (OQ-RF1).
