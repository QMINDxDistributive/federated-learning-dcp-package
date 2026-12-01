# Open Questions

| Field | Value |
|---|---|
| Owner | Everyone |
| Status | Skeleton |
| Last updated | 2026-11-30 |

Add anything unknown here instead of guessing. When a question is resolved, set its
status to `Resolved` and link the decision record in `specs/decisions/`.

Status values: `Open`, `In discussion`, `Resolved`.

Questions that need an answer from Distributive are collected in
[questions-for-alex.md](questions-for-alex.md), and linked back to the IDs below.

| ID | Question | Area | Raised by | Owner | Status | Resolution / decision |
|---|---|---|---|---|---|---|
| OQ1 | Who is the second logistic regression team member? | Team | Repo setup | Theo | Resolved | Henrique (FedAvg) and Lukas (Newton), with Theo as lead. Team review 2026-11-29 |
| OQ2 | What is the exact GitHub org name? Specs say "QMind Distributed"; the repo URL uses `QMINDxDistributive`. | Repo | Repo setup | TODO | Open | |
| OQ3 | What language(s) and runtime will the package and worker script use? | Shared | Repo setup | Everyone | Open | |
| OQ4 | What license will the public package use? | Shared | Repo setup | Everyone | Open | |
| OQ5 | What datasets will be used for development, testing, and model-quality checks? | Shared | Repo setup | Mohsan | Open | LR track proposal in the [LR test plan](../logistic-regression/test-plan.md#test-datasets) (2026-11-14); needs the random forest track's input |
| OQ6 | How will the package be distributed publicly (package registry, source only, other)? | Shared | Repo setup | Everyone | Open | |
| OQ7 | What are the DCP worker runtime constraints (e.g. WASM, available APIs, memory, slice time and input/result byte limits)? | DCP | Repo setup | TODO | Open | Asked as A20 and A21 in [questions-for-alex.md](questions-for-alex.md) |
| OQ8 | What does DCP provide for local or mocked testing without a live network? | DCP / testing | Repo setup | TODO | Open | |
| OQ9 | Who creates and manages compute groups, and how are workers authorized to join them? | DCP | Repo setup | TODO | In discussion | Alex, 2026-11-25: in dev, assume the compute groups we need exist. In production, Distributive would either set them up in advance or add a feature for it. Not a concern for the initial library. Compute groups are meant to be the trust mechanism for which work runs. See A1, A3, A11 in [questions-for-alex.md](questions-for-alex.md) |
| OQ10 | What is the minimum worker participation for a training run to count as successful (R8)? | Shared | Repo setup | Everyone | Open | |
| OQ11 | Where are successful slice results persisted (R9), and who can access them? | Shared | Repo setup | Everyone | In discussion | Alex, 2026-11-25: DCP sees results along the way unless the job uses Remote results, which sends them to a secure third party. Storage, access and retention remain open. [Decision 0008](../decisions/0008-validate-and-persist-site-results.md) proposes the reuse contract. See A18 in [questions-for-alex.md](questions-for-alex.md) |
| OQ12 | Approve site-local remote data as the requirement for every package DCP run, including public fixtures. | Shared / DCP | Team meeting 2026-11-08 | Theo | In discussion | [0007](../decisions/0007-require-site-local-training-data.md) proposes replacing [0001](../decisions/0001-v0-1-send-data-with-slices.md), based on the [remote showcase](../decisions/0004-remote-data-on-site-laptops.md#end-to-end-test-2026-11-17). Confirm with Distributive (A19 in [questions-for-alex.md](questions-for-alex.md)) |
| OQ13 | Does the site-local DCP loop ship in v0.1 or v0.2? | Shared / planning | Alex email | Theo | Open | The first DCP release must pass the [remote DCP gate](test-plan.md#passfail-criteria). |
| OQ14 | How does a user choose the model type, and do both tracks share one `train` entry point? Today `src/index.js` exports only the logistic regression `train`. | Shared / API | Shared plan merge | Everyone | Open | See [Public API](implementation-plan.md#public-api) |
| OQ-LR1 | Binary logistic regression only, or also multiclass (softmax)? | Logistic regression | LR draft | Theo | Resolved | Binary only ([0003](../decisions/0003-lr-scope-site-rules-class-weights.md)) |
| OQ-LR2 | Alex's outcome metrics include continuous scores (DAPSA, PASI). Does this track also need linear regression, or is that a separate track? | Logistic regression | Research summary | Theo | Resolved | Stretch goal after v0.1 ([0003](../decisions/0003-lr-scope-site-rules-class-weights.md)) |
| OQ-LR3 | Default `method`: FedAvg first (2026-11-04 plan) or Newton-style? Decide after measuring round latency (test LR-E3). | Logistic regression | LR draft | Theo | Resolved | Newton-style. `method` is a string, `"newton"` (default) or `"fedavg"`; the automatic switch added 2026-11-29 was dropped 2026-11-30 ([0002](../decisions/0002-newton-default-method.md)) |
| OQ-LR4 | Minimum rows per site (`minSiteRows`), and should it scale with the number of features d (e.g. Newton requires n_k > d(d+1)/2)? | Logistic regression | LR draft | Theo | Resolved | `minSiteRows: "auto"` = max(50, numbers sent per round), plus `siteSizeCheck` ([0003](../decisions/0003-lr-scope-site-rules-class-weights.md)) |
| OQ-LR5 | Is sharing a site's Hessian (Newton-style) acceptable for v0, given that it reveals more than coefficients? | Logistic regression / privacy | Research summary | Theo | Resolved | Yes for v0.1 public data; revisit before real patient data ([0003](../decisions/0003-lr-scope-site-rules-class-weights.md)). Alex, 2026-11-25: aggregate stats may be fine, so send them over the wire for now. DCP can see results unless Remote results is used. Privacy review with Alex planned for the week after 2026-11-25 (A18) |
| OQ-LR6 | When a site is still missing after retries, should a Newton-style round proceed without it (result no longer equals pooled training) or wait/abort? | Logistic regression | LR draft | Theo | Resolved | Retry, then proceed with responders and mark the round partial ([0003](../decisions/0003-lr-scope-site-rules-class-weights.md)) |
| OQ-LR7 | How is real hospital data harmonized before training: a shared data template, units, category coding, missing values? (Applies to both tracks. See [harmonization](implementation-plan.md#data-harmonization).) | Shared / data | Theo, 2026-11-14 | Theo | Open | |
| OQ-LR8 | What feature count should switch `method: "auto"` from Newton to FedAvg (`maxNewtonFeatures`)? | Logistic regression | Team review 2026-11-29 | Theo | Resolved | Dropped 2026-11-30: no automatic switch. Users choose `"fedavg"` explicitly ([method selection](../logistic-regression/implementation-plan.md#method-selection)) |
| OQ-RF1 | Should the first forest use site-trained trees and equal votes per tree with a fixed budget per site? When should site sample size affect a site's voting weight? | Random forest | RF draft | Nate | In discussion | [Proposed decision 0005](../decisions/0005-rf-site-trained-trees.md) |
| OQ-RF3 | What minimum participation makes a partial forest usable? The shared policy is OQ10 and result storage is OQ11. This asks only for the random forest value (Proposed default: `minParticipants` = 2). | Random forest | RF draft | Nate | Open | |
| OQ-RF4 | Which held-out dataset, baseline, and quality threshold are required for sign-off? See OQ5. | Random forest | RF draft | Nate | Open | |
| OQ-RF5 | What tree settings and defaults fit the agreed runtime, result payload, and model size budgets? See OQ7. | Random forest | RF draft | Nate | Open | |
| OQ-RF6 | Which external library trains the forest, and how are trees saved and loaded as JSON so site batches combine? Or do we keep the hand-written version? | Random forest | Supervisor meeting 2026-11-30 | Unassigned | Open | Leading option: scikit-learn on DCP's Pyodide worktime (Python accepted 2026-11-30), pending A23. See [library candidates](../random-forest/library-candidates.md). Needs composability, a self-contained work function, and a dependency decision record. Research in December if exams allow, otherwise January |
| OQ15 | Does DCP's built-in update signal cover the 5-second site heartbeat and logging, so we do not need a custom channel? | DCP / shared | Supervisor meeting 2026-11-30 | Theo | Open | Check before building more of the custom heartbeat. See A22 in [questions-for-alex.md](questions-for-alex.md) |
