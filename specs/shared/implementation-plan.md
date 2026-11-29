# Shared Implementation Plan

| Field | Value |
|---|---|
| Owner | Everyone |
| Status | Draft |
| Last updated | 2026-11-29 |
| Related | [summary.md](summary.md), [test-plan.md](test-plan.md), [dependencies.md](dependencies.md), [open-questions.md](open-questions.md) |

> **Ownership rule.** Anything that does not depend on the model lives here: DCP, jobs, compute
> groups, the worker script, the site data format, validation, failure handling, saved results,
> the model file envelope, and dependencies. A track plan describes only what is specific to its
> model (maths, hyperparameters, what a site computes, how results combine, model-specific
> payload) and links here for everything else. If a rule applies to both tracks, it belongs in
> this file, not in either track plan.
>
> Track plans: [logistic regression](../logistic-regression/implementation-plan.md),
> [random forest](../random-forest/implementation-plan.md).

Status of the code: the shared runners and the logistic regression track exist as a prototype
(`src/`, `demo/`). Where this plan describes behavior that the prototype does not have yet, the
text says so.

## Architecture

```
coordinator (user machine)                DCP scheduler                  each site's machine
──────────────────────────                ─────────────                  ───────────────────
train(...)                                                               site agent (fl-agent.js)
 ├─ validate settings (before any job)                                    ├─ serves rows on 127.0.0.1
 ├─ per round: one job per site ──────▶  routes each job to that site's ─▶ DCP worker (only that
 │            ◀── site result ─────────   compute group                    site's compute group)
 ├─ validate and save each result                                         │   work function reads rows
 ├─ combine results (track-specific)                                      │   locally, returns a result
 └─ export model (shared envelope)  ◀── heartbeats: name, row count, feature names (never rows)
```

| Component | Runs on | Responsibility |
|---|---|---|
| Coordinator | User machine | Validates settings, deploys jobs, validates and saves results, combines them, exports the model |
| Runner | Coordinator machine | Executes one round for every site and returns results. Local runner: in process, no DCP. DCP runner: one DCP job per site |
| Work function | A DCP worker, or in process for local runs | What one site computes in one round. Track-specific content, shared constraints ([below](#work-function-constraints)) |
| Site agent and DCP worker | Each site's machine | Hosts the site's rows locally and runs only that site's jobs ([worker script](#worker-setup-script)) |
| DCP scheduler | DCP | Hands jobs to workers. Never sees rows in remote data mode |

## Modules and responsibilities

Shared modules only. Each track lists its own files in its own plan:
[LR modules](../logistic-regression/implementation-plan.md#modules-and-responsibilities),
[RF file layout](../random-forest/implementation-plan.md#file-layout).

```
package.json             exact-pinned dependencies, npm scripts
src/
  index.js               public exports for all tracks
  runners/               shared: local runner and DCP runner
  lr/                    logistic regression track
  rf/                    random forest track (planned)
test/                    node --test suites and fixtures
tools/                   data preparation and reference scripts (Python, not shipped)
demo/                    showcase app: coordinator server, dashboard, join page (not package API)
fl-agent.js              standalone site agent, Node built-ins only (decision 0004)
specs/                   specs and decision records
```

| Module | Responsibility | Runs where |
|---|---|---|
| `src/index.js` | Public exports. Loads the DCP runner lazily, so local use needs no `dcp-client` | User machine |
| `src/runners/local.js` | Runs every site's work function in process. Arguments and results go through JSON, as they would over DCP | User machine |
| `src/runners/dcp.js` | One DCP job per site per round, all sites deployed together. Result events, retries, per-site events for the dashboard | Coordinator machine |
| `src/runners/dcpJob.js` | Runs a one-slice job and returns its result as soon as it exists ([retrieval](#discrete-jobs)) | Coordinator machine |
| `src/runners/dcpInit.js` | Loads `dcp-client`, sets identity, unlocks the payment keystore once | Coordinator machine |
| `fl-agent.js`, `demo/agent.js` | Site agent ([worker script](#worker-setup-script)) | Site machine |

**Gap to close.** `local.js` and `dcp.js` currently import the logistic regression work function
directly. They need to take the work function as an input before the random forest track can
reuse them (TODO, owner: shared).

### Public API

- `train({ runner, hyperparameters, onEvent })` returns the trained model object (R4). `onEvent`
  receives progress events.
- A **runner** exposes `siteNames` and `runRound(stage, args, round, context)`. The context
  supplies the run ID, ordered target sites, snapshot IDs, the track payload validator, and
  a save callback. The coordinator supplies the validator and callback. The runner applies
  them on arrival and returns each requested site's accepted payload or explicit missing
  outcome in the requested order. See [decision 0008](../decisions/0008-validate-and-persist-site-results.md).
- Each DCP **site** supplies a unique site ID, a loopback data URL, a distinct compute group,
  and pinned-snapshot metadata (snapshot ID, row count and ordered feature names).
- TODO (OQ14): how a user chooses the model type, and whether both tracks share one `train` entry
  point. Today `src/index.js` exports only the logistic regression `train`.

### Hyperparameter validation

Rules for every track (R2):

- Validation runs on the coordinator **before any job is deployed**. Workers receive only
  validated values.
- Unknown keys are an error.
- A key that does not apply to the chosen variant (for example `learningRate` with
  `method: "newton"`) is an error, not silently ignored.
- Range and type errors name the setting and the allowed values.
- Anything that depends on the sites (for example a limit tied to the number of features) is
  checked on the coordinator from site metadata, before training starts.

Settings that every track accepts. A track plan does not repeat these. It lists only its defaults
where they differ:

| Setting | Meaning | Valid values | Default |
|---|---|---|---|
| `minParticipants` | Fewest sites that must return a valid result in a round for the run to continue (R8) | integer 1 to K | LR: K (all sites). RF: 2, **Proposed** (OQ-RF3) |
| `roundTimeoutMs` | How long to wait for one attempt of a round before redeploying the missing sites | integer > 0 | 300 000 (5 minutes) until job latency is measured ([S-E2](test-plan.md#dcp-end-to-end-tests)). The runner must use the resolved value. The prototype runner (`src/runners/dcp.js`) still defaults to 60 000 |
| `maxRoundRetries` | Redeployments of the sites still missing after a timeout or failed result | integer ≥ 0 | 3 to start ([0008](../decisions/0008-validate-and-persist-site-results.md)). The prototype still defaults to 2 |

K is the number of sites. A round uses one job per targeted site, before cache hits and retries.

## Site data

Each site holds its rows locally and supplies them as one JSON file:

```json
{ "featureNames": ["age", "flag"], "X": [[30, 0], [65, 1]], "y": [0, 1] }
```

**Rules** (both tracks currently train binary classifiers):

- Require nonempty, unique feature names, one label per row, and rows of exactly that
  feature width. Every feature is numeric and finite. Sites encode each categorical feature
  the same way.
- Every site has the same features, in the same order, with the same names.
- The label is binary, coded `0` or `1`.
- No missing values in v0. A row with a missing value fails validation. Imputation is a non-goal.
- Every site has at least one row of each class.
- Minimum site size is a track rule (it depends on what the model sends), not a shared rule.

**Where each check runs.** The coordinator checks settings, ordered feature names, snapshot
metadata and metadata-based track limits before dispatch. The site validates shape, finite
features, labels and track data rules against the pinned rows before computing its payload.
It also checks the actual feature order and row count against the metadata. In LR, round 0
performs these checks before the first optimization round. RF performs them at the start
of its training slice. A validated site-data error stops the run with the site and a safe
error code. Results already saved for other sites can be retained under the fingerprint rules.

### Data harmonization

Real hospitals record the same information differently: column names, units (for example
cholesterol in mg/dL or mmol/L), category coding, missing columns, missing values, and outcome
definitions (for example ACR20 at 3 or 6 months). Different *patients* at each site are expected
and handled by training. Different *recording* of the same thing is not, and some of it (units,
outcome definitions) passes validation silently.

Federated health networks handle this by agreeing a common data model up front: one document
listing every column, its unit, its coding, and the outcome definition. Each hospital converts
its own records to that format with a script that runs inside the hospital.

This package checks and does not fix. Hospitals convert their own data, and the checks above
validate it. A track may add warn-only checks that catch mismatches the rules cannot (the
logistic regression [site shift check](../logistic-regression/implementation-plan.md#site-shift-check)
is one). The shape of the common data model for PsA (columns, units, coding, outcome definition,
missing-value rule) is OQ-LR7.

## Model output format

Every model file is JSON with this envelope. A track adds its own payload next to it.

```json
{
  "formatVersion": 1,
  "modelType": "logistic-regression",
  "featureNames": ["age", "bmi"],
  "training": {
    "runId": "run-2026-11-23-01",
    "hyperparameters": { "...": "resolved values, not user input" },
    "participation": [
      { "round": 1, "sites": ["site-a", "site-b"], "missing": ["site-c"] }
    ],
    "warnings": [],
    "trainedAt": "2026-11-23T10:00:00Z"
  }
}
```

| Key | Meaning |
|---|---|
| `formatVersion` | Integer, versioned separately for each `modelType`. A loader rejects versions it does not know |
| `modelType` | `"logistic-regression"` or `"random-forest"` |
| `featureNames` | Ordered. Input rows must have exactly this length and order |
| `training.runId` | Identifies the run that produced the model. Also keys saved results ([Result persistence](#result-persistence)) |
| `training.hyperparameters` | The resolved values used, including defaults |
| `training.participation` | One entry per round: sites that contributed and sites that did not. A round with missing sites is partial |
| `training.warnings` | Warn-only findings from validation, in order |
| `training.trainedAt` | ISO-8601 timestamp |

This envelope is **Proposed**. It replaces two earlier shapes (the logistic regression draft used
a bare list of site names per round, the random forest draft a `version` string and
`contributing_sites`). Track-specific keys, such as `training.method` or `trees`, are defined in
the track plan.

**Inference (R5).** Loading and predicting use only JSON parsing and arithmetic, with no
dependency on this package or DCP. The package's `load` and `predict` also check the model before
use:

- reject an unknown `formatVersion`, a `modelType` that does not match, or a malformed payload;
- reject an input row whose length differs from `featureNames`, or that holds a non-finite value.

Each track shows a short reference `predict` that needs no imports.

## Data flow

1. The coordinator validates settings and known site metadata, then dispatches job arguments
   and one loopback data URL per site.
2. The site's own worker loads the pinned snapshot and returns the track payload or a typed
   site-data error. The runner validates and saves each valid result on arrival.
3. The coordinator combines the accepted results and exports the model.

Rows stay on the site, including for public and synthetic fixtures. DCP slice inputs,
arguments, results, saved results, logs and exports contain no rows (R6).
[Decision 0007](../decisions/0007-require-site-local-training-data.md) requires this for
every package DCP run. The local development runner reads test fixtures in process and
makes no DCP jobs. The historical inline diagnostic is outside the package contract.

**Data source boundary.** The loader supplies the same validated rows to the track algorithm
in local and remote runs. The remote worker checks the site and snapshot before computing.

## DCP job design

### DCP remote data

In remote data mode a job's input is a `RemoteDataSet` holding one URL, on the site's own machine
(for example `http://localhost:7071/data.json`). The worker on that machine fetches the URL, so
rows never go through DCP (R6, R7). Safeguards, from
[decision 0004](../decisions/0004-remote-data-on-site-laptops.md):

- The URL is bound to `127.0.0.1`, so only processes on that machine can read it.
- The worker may fetch only that origin (`dcp-worker --allow-origin`).
- Before dispatch, the runner requires a loopback URL and an explicit compute group for
  each site. No group may be shared by two sites in a run. Missing or duplicate bindings
  fail validation. The remote runner has no default or global group fallback.
- The worker checks the local endpoint's site ID and snapshot ID against the job arguments
  before computing. The runner checks the same identity on the response.

Remote data may reach the work function as an object, a JSON string, or bytes. The loader parses it.

### Discrete jobs

**One job per site per round, with one slice each. All K jobs of a round are deployed together.**

One job with K slices does not work. DCP hands slices to whichever workers ask first, so one
site could receive two slices and another none, and a slice could run on a machine that does not
hold its rows. Every algorithm here needs each site exactly once per round.

| Item | Value |
|---|---|
| Slice input | A remote loopback URL for the pinned site snapshot |
| Slice arguments | `runId`, `round`, `stage`, `siteId`, `snapshotId`, and track arguments |
| Slice result | Strict JSON with those identity fields and either `payload` (track schema) or `error` (an allowlisted site-data or track error code) |
| Jobs per run | Up to K initial jobs per round before cache hits, plus retries for pending sites. LR has a stats round and may have a final evaluation round |
| Payment | A fixed DCC offer per slice (`dccPerSlice`, default 1), because the market price has no per-slice ceiling. A run costs about K × rounds × `dccPerSlice` plus retries |

**Result retrieval.** The runner takes whichever comes first: the pushed `result` event, polling
the scheduler's result service, or `exec()` resolving. It fails fast on `nofunds`, `error`, and
`cancel`. This exists because the `complete` event sometimes arrived late or never in testing
(`src/runners/dcpJob.js`).

**Mapping to Distributive's suggested package shape** (Alex Salgo, email received by 2026-11-08):

| Alex's function | This package |
|---|---|
| `trainModelOnDcp(args)` | `train()`: validate, loop over rounds, return the model |
| `loadLocalData(args)` | The loader behind the [data source boundary](#data-flow) |
| `createModel(args)` | Track-specific starting state |
| `deployDcpTrainingStep(...)` | `runner.runRound`: one job per site, results saved as they arrive |
| `configureJob(job, host)` | The DCP runner's job setup: compute groups, `job.on()` handlers, result validation |
| `workFunction(sliceData, sliceArgs)` | The track's work function |
| `aggregateResults(args, model)` | The track's combine step, plus its stop rule |

Alex's order of work is the work function, then aggregation, then the DCP loop (which may wait
for v0.2). The [work breakdown](#work-breakdown) follows it.

### Work function constraints

- **Self-contained.** DCP ships the function as source text (`Function.prototype.toString`). It
  cannot use `require()`, closures over module scope, or helpers defined outside it. Everything it
  needs, including helpers and any random number generator, sits inside it. How shared modules could
  ship to workers is OQ3 and OQ7.
- **Same code everywhere.** The local runner and the tests call the same function that DCP runs,
  so tests cover what runs on workers.
- **Sandbox.** No filesystem access and limited network access. DCP provides a global `progress()`
  that does not exist elsewhere, so the function checks for it.
- **Results.** Strict shared identity fields and the allowlisted track payload or a safe
  site-data error code. No raw values in errors or arbitrary extra fields.
- **Floating point.** Results differ slightly between devices, so comparisons use tolerances.

### Compute groups

A compute group is DCP's only way to limit which workers run a job. Jobs **attach** to a group and
workers **join** one.

- Remote data mode needs **one compute group per site, with that site's worker as its only
  member**. A job can then run only there. One shared group is not enough, because DCP chooses
  which member takes each job, so a job would often land on the wrong machine, fail, and be retried.
- `dcp-client` cannot create groups. Distributive creates them, as a pool to borrow from (for the
  demo, `qmind-fl-1` to `qmind-fl-5`). The pool size caps how many sites can join at once.
- A hospital would have a long-lived group of its own, which also acts as its consent: its worker
  runs nothing that is not attached to it.
- Group secrets reach site agents over plain HTTP in the demo. That is acceptable for a demo and not
  for real data.

Ways to remove the manual setup (creating groups from code, sending a job to one specific worker,
limiting workers to approved work functions) are in
[questions-for-alex.md](questions-for-alex.md). Who creates groups and authorizes workers is OQ9.

### Worker setup script

Site operators run one command, given by the coordinator's join page. It downloads `fl-agent.js`,
a single file that uses only Node.js built-ins (Node 20 or later). The agent:

1. serves the site's data file at `http://localhost:<port>/data.json`, bound to `127.0.0.1`;
2. advertises its site ID, the pinned snapshot ID, row count and feature names, and
   receives its compute group;
3. starts a DCP worker that joins only that group (`--join`, `--no-global`) and may fetch only its
   own port (`--allow-origin`);
4. sends a heartbeat every 5 seconds. A site that stops shows as offline after about 15 seconds.
   Ctrl+C leaves the session, stops the worker, and returns the group to the pool.

Tested on Windows and macOS (end-to-end test, 2026-11-17, recorded in decision 0004). Identity
comes from `DCP_API_KEY` or keystores in `~/.dcp/`, and keys are never committed
([credentials](../../demo/dcp-credentials.md)). The demo runs the evaluator in Node mode, which
`dcp-worker` warns is not for production (TODO, [0004](../decisions/0004-remote-data-on-site-laptops.md)).

## Training rounds or aggregation

The shared structure is: one round is one job per site, and the coordinator combines the K results
before the next round. How many rounds, what a site computes, and how results combine are
track-specific:

- Logistic regression: [training rounds](../logistic-regression/implementation-plan.md#training-rounds-or-aggregation)
- Random forest: [site training and aggregation](../random-forest/implementation-plan.md#site-training-and-aggregation)

## Failure handling

Rules for every track (R8, R9):

1. **Validate on arrival.** The runner checks run, round, stage, site and snapshot identity
   and calls the track validator. Transport failures and invalid results leave the site pending.
   An identity-matched, well-formed site-data error for invalid shape, values, labels,
   or a violated track data rule is terminal and returns no model. A track can add its own
   terminal error codes to the allowlist ([logistic regression: FedAvg
   divergence](../logistic-regression/implementation-plan.md#divergence)). A worker that cannot
   confirm the required site or snapshot returns a retryable failure.
2. **Retries.** Each attempt starts a round deadline of `roundTimeoutMs`. The runner saves
   valid results as they arrive, then redeploys only pending sites up to `maxRoundRetries`
   times. Expired attempts are closed and their late results are ignored. A round therefore
   waits at most `roundTimeoutMs` × (1 + `maxRoundRetries`) for a site, which is 20 minutes
   with the defaults. Then the participation rule below applies.
3. **First saved valid result wins.** For a matching run, round and site, a duplicate cannot
   replace a saved result or count towards participation. A save failure is surfaced to the
   caller. An unsaved result is not accepted for aggregation.

4. **Participation.** After retries, if at least `minParticipants` sites returned valid results,
   the round continues with them, and the missing sites are recorded in `training.participation`.
   What "continues" means is track-specific. Below `minParticipants` the run stops, keeps its saved
   results, and returns an error that names the missing sites. It returns no model.

The prototype retries but does not yet implement partial participation: `train()` requires
`minParticipants` to equal K.

### Result persistence

(R9.) Each valid site result is saved as it arrives. Where, in what format, and for how long are
open (OQ11). See [decision 0008](../decisions/0008-validate-and-persist-site-results.md).

- **Key.** Run ID, round, and site.
- **Snapshot.** The site pins an immutable local view of rows, labels, feature order, and
  row order. It advertises an opaque snapshot ID, which survives restart only while the same
  immutable view can still be served. A changed input gets a new ID. The worker checks and
  echoes the snapshot it used.
- **Fingerprint.** Record the model and work-function version, stage, round arguments,
  resolved settings, and snapshot ID. Reuse only a valid result whose fingerprint matches
  and whose snapshot the site confirms. If a run's pinned snapshot cannot be verified,
  restart from the point affected by the change. Invalidate dependent state and reuse
  independent results only when their fingerprints still match.
- **Checkpoints.** Multi-round tracks save coordinator state after each completed round.
  Store each checkpoint atomically so a restart sees either the old or the new state.
- **Contents.** Saved results use the strict result schema. Checkpoints have their own
  schema for model state, aggregates, and metadata. Neither contains rows (R6).

## Privacy

- Release testing uses public or synthetic data under the same locality rule as any package
  run. Before real patient data, review track payloads, result transport, site authorization,
  storage access and retention. DCP sees ordinary results in transit
  ([A18](questions-for-alex.md#trust-and-governance)).
- What leaves a site is defined by the track. Each track states what its results could reveal
  and what limits it applies.
- Secure aggregation and differential privacy are not built in v0 (see
  [non-goals](summary.md#non-goals)).

## Dependencies

[Policy](dependencies.md): minimize, pin exact versions, record every package in the table.

- `dcp-client`, pinned to exactly `5.9.0`, used only by the DCP runner and the demo
  ([decision 0006](../decisions/0006-dcp-client-dependency.md)).
- Work functions and model inference use no packages in either track. Each track plan names the
  small pieces it writes by hand.

## Work breakdown

Shared tasks, in Alex's order. Track tasks are in each track plan. Owners were assigned at the
2026-11-29 team review.

| # | Task | Requirement IDs | Release | Owner | Status |
|---|---|---|---|---|---|
| S1 | Local runner: all rounds in one process, no DCP | R1, R4 | v0.1 | Unassigned | Prototype (`src/runners/local.js`) |
| S2 | Runners take the work function as an input, so both tracks reuse them | R1, R3 | v0.1 | Theo | Not started |
| S3 | DCP runner: one job per site per round, result events, timeouts, retries | R3 | v0.1 or v0.2 (OQ13) | Unassigned | Prototype (`src/runners/dcp.js`) |
| S4 | Settings validation shared rules and the shared settings | R2 | v0.1 | Lisa | Not started |
| S5 | Model envelope, `load`, and `predict` checks | R4, R5 | v0.1 | Lisa | Not started |
| S6 | Partial participation (`minParticipants`) | R8 | With S3 | Unassigned | Not started |
| S7 | Result persistence with fingerprints, and checkpoint support | R9 | With S3 | Unassigned | Not started |
| S8 | Site agent and join flow | R10 | Showcase | Unassigned | Prototype (`fl-agent.js`, `demo/`) |
| S9 | Remote data loader | R6, R7 | With S3 ([0007](../decisions/0007-require-site-local-training-data.md)) | Unassigned | Prototype for the demo ([0004](../decisions/0004-remote-data-on-site-laptops.md)) |
| S10 | Public API and model-type selection | R4 | v0.1 | Theo | Not started (OQ14) |
| T | Shared test suite ([shared test plan](test-plan.md)), growing as shared code lands | R1 to R10 | v0.1 | Lisa | Not started |

### Spec follow-ups

| # | Task | Open questions | Owner |
|---|---|---|---|
| P3 | Settle language, license, distribution, minimum participation, result storage, DCP loop release and public API | OQ3, OQ4, OQ6, OQ10, OQ11, OQ13, OQ14 | Everyone |
| P4 | Settle random forest voting, minimum sites, quality threshold and size limits | OQ-RF1, OQ-RF3 to OQ-RF5 | Nate |
| P5 | Propose the datasets for both tracks | OQ5 | Mohsan |
| P6 | Take the open questions to Distributive, including site-local data, and hold the privacy review | [Questions for Alex](questions-for-alex.md) | Theo |
| P7 | Update the specs for Alex's 2026-11-25 answers on long-lived jobs and Remote results | A12, A18 | Theo |
| P8 | Review the decision records for your track | [Decision records](../decisions/README.md) | Everyone |
| P9 | Find round times from the November 17 DCP run before decision 0002 is accepted | OQ-LR3 | Lukas |

## Owners

| Area | Owner(s) |
|---|---|
| Public API | Theo |
| Hyperparameter validation | Lisa |
| Model output format | Lisa |
| DCP job design | TODO |
| Worker setup script | TODO |
| Result persistence | TODO |
