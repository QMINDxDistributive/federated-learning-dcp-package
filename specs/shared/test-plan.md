# Shared Test Plan

| Field | Value |
|---|---|
| Owner | Everyone |
| Status | Draft |
| Last updated | 2026-11-29 |
| Related | [summary.md](summary.md), [implementation-plan.md](implementation-plan.md) |

> **Ownership rule.** A test that checks behavior shared by both tracks (DCP, validation, failure
> handling, saved results, data locality, the model envelope) is written once here. **Each track
> runs every shared test against its own model**, using its own fixture and result schema. A track
> test plan lists only tests of its model's maths and payloads, plus any track-specific condition
> on a shared test. Each test names the requirement IDs (R1 to R10) it covers.

Test case format: `ID | description | requirement IDs | expected result`

## How a track uses these tests

For every shared test, the track supplies: a seeded fixture, its result schema, and the model's
settings. A shared test passes for a track only when it passes with that track's inputs. Each
track plan states its fixture and records any extra pass condition.

| Track | Fixture and schema defined in |
|---|---|
| Logistic regression | [LR test plan](../logistic-regression/test-plan.md#running-the-shared-tests) |
| Random forest | [RF test plan](../random-forest/test-plan.md#running-the-shared-tests) |

## Fixtures

- **Synthetic**, generated in the tests from a fixed seed, with known structure. Used for exactness,
  validation, partial participation, and recovery tests.
- **BRFSS sample states** (`demo/data/sites/`): five states, a binary arthritis label, 10 numeric
  features, 150 to 3 000 rows per site (new-york 3 000, florida 1 000, washington 400, minnesota 250,
  alaska 150). Both tracks can train on them.
- Track-specific datasets (for example LR's Fed-Heart-Disease) are listed in the track test plan. The
  agreed set for quality checks is OQ5.

## Tolerances

Floating-point results differ between devices, so no test compares floats exactly. Each test states
its tolerance. Numeric thresholds for a model's maths are in the track test plan.

## Unit tests

| ID | Description | Req | Expected |
|---|---|---|---|
| S-U1 | Export a model, reload it from JSON, and predict | R4, R5 | Predictions identical before and after the round trip |
| S-U2 | Load a model with an unknown `formatVersion`, the wrong `modelType`, or a malformed payload | R5 | Rejected with an error that names the problem |
| S-U3 | Predict with a row of the wrong length, or one holding NaN or Infinity | R5 | Rejected with an error |
| S-U4 | Copy the track's reference `predict` into a file with no imports and run it | R5 | Matches the package's `predict` |

## Integration tests

These run every round in one process with the local runner and no DCP.

| ID | Description | Req | Expected |
|---|---|---|---|
| S-I1 | Local runner whose sites finish in a different order each time | R1 | Results come back in `siteNames` order, and the model is the same |
| S-I2 | Train twice with the same settings, seed (if applicable), and inputs on one machine | R1 | Equivalent fitted payload, predictions, and nonvolatile training metadata. Run IDs and timestamps may differ |
| S-I3 | Inspect what the local runner passes to a work function and what it returns | R1, R3 | Exercise JSON round trips for the job arguments and result envelope. Local fixture rows reach the work function separately |

## DCP end-to-end tests

These need the DCP loop (S3 in the [work breakdown](implementation-plan.md#work-breakdown)), which may
arrive in v0.2 (OQ13). Until then, the local runner tests are the main check.

| ID | Description | Req | Expected |
|---|---|---|---|
| S-E1 | Same seeded fixture on the local runner and on real DCP, with one worker per site | R3, R7 | The two models match within the track's tolerance. Each site returns a valid result |
| S-E2 | Record time from deploy to last result per round, and result bytes per site, for representative supported site counts (target 2, 4, and 8 with enough compute groups) | R3 | Numbers recorded. They set the `roundTimeoutMs` default and feed each track's budget checks |
| S-E3 | Each site's job runs only on that site's compute group. Check worker logs | R7, R10 | Correct placement. Missing, duplicate, or non-loopback bindings fail before dispatch |
| S-E4 | Run the worker script on a clean machine | R10 | It serves the data on `127.0.0.1`, joins only its group, fetches only its own origin, sends heartbeats, and returns the group on exit |
| S-E5 | In a controlled fixture, present the worker with the wrong site ID or a stale snapshot ID | R6, R10 | The worker refuses to compute. The runner treats the result as invalid and retries only the pending site |

## Invalid-input tests

S-V1 to S-V3 and S-V8 fail before dispatch. S-V2 applies to tracks with multiple methods.
S-V4 to S-V7 and S-V9 may be detected after
dispatch, where the rows live, but before that site computes its track payload.
The run stops with a safe error naming the site or setting and returns no model.
Saved results from other sites may remain for recovery.

| ID | Description | Req |
|---|---|---|
| S-V1 | Unknown hyperparameter key | R2 |
| S-V2 | A key that does not apply to the chosen variant | R2 |
| S-V3 | Out-of-range or wrong-type values, and `minParticipants` greater than the number of sites | R2 |
| S-V4 | Non-numeric or non-finite feature value at one site | R6 |
| S-V5 | Missing value at one site | R6 |
| S-V6 | Label not in {0, 1} | R6 |
| S-V7 | A site with only one class | R6 |
| S-V8 | Feature names or order differ between sites | R6 |
| S-V9 | Row width or label count disagrees with feature or row count | R6 |

## Partial-participation tests

Use a local runner that can drop a chosen site in a chosen round.

| ID | Description | Req | Expected |
|---|---|---|---|
| S-P1 | Drop sites until exactly `minParticipants` remain, then one fewer | R8 | At the minimum: completes and records the missing sites in `training.participation`. One fewer: stops with an error naming the missing sites, keeps saved results, returns no model |
| S-P2 | One site returns a valid result, while another returns NaN, a bad shape, or the wrong result identity | R8 | The valid result is saved on arrival. Only the failed site is retried. A late response from an expired attempt is ignored |

## Failed-job recovery tests

| ID | Description | Req | Expected |
|---|---|---|---|
| S-C1 | Interrupt a round after some sites returned, then resume with identical inputs | R9 | Only the missing sites are redeployed. Saved results are reused |
| S-C2 | Resume with a changed seed or settings, or changed rows with identical names and row count | R9 | Dependent results and checkpoints are invalidated. Any reused result has a confirmed snapshot and matching fingerprint |
| S-C3 | Send a duplicate result or interrupt just after persisting the first valid result | R9 | The first durable result is kept and counted once |

## Data-locality checks

| ID | Description | Req | Expected |
|---|---|---|---|
| S-L1 | Validate every site result against the track's strict schema | R6 | No extra keys. No row-level data |
| S-L2 | With public or synthetic fixtures, inspect submitted slice inputs and arguments, result schemas, logs, checkpoints, and exports for row-shaped payloads or controlled canary records | R6 | No training rows leave the site |
| S-L3 | Remote data mode: inspect job inputs and traffic through DCP | R6, R7 | The data input holds only a loopback URL. Worker read evidence and inspected DCP traffic show that rows are fetched locally and do not cross DCP |
| S-L4 | Validate saved results and checkpoints against the track's schema | R6, R9 | Results match the track result schema. Checkpoints match the coordinator-state schema. Both exclude rows |

Claim full R6 and R7 coverage only after S-L3 passes against real remote execution.

## Model-quality checks

Each track compares its federated model with a baseline on a held-out set, using its own metrics
and thresholds. For every track:

- Report per-site metrics and confidence intervals, as well as aggregate metrics.
- Record the split, the seed, and the model size.
- Use the same holdout for every compared model.

Track-specific checks: [LR](../logistic-regression/test-plan.md#model-quality-checks),
[RF](../random-forest/test-plan.md#model-quality-and-payload-checks).

## Pass/fail criteria

- **Local gate:** all S-U, S-I, S-V, S-P, S-C, S-L1 and S-L4 tests pass in process.
  The local gate does not claim DCP execution or remote locality.
- **Remote DCP gate:** the local gate passes. S-E1, S-E3 to S-E5, and S-L2 to S-L3
  pass on real DCP and S-E2 is recorded for that track. Exercise a remote retry and
  resume using S-P2 and S-C1. Report the tested evaluator and topology. The
  November 17 showcase supplies evidence for the prototype path, while each
  release checks its own packaged runner and track.

The release also needs each track's own pass criteria.
