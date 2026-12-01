# Random Forest Library Candidates

| Field | Value |
|---|---|
| Owner | Unassigned |
| Status | Draft (web search and usage check, 2026-11-30) |
| Last updated | 2026-11-30 |
| Related | [Implementation plan](implementation-plan.md), [dependency policy](../shared/dependencies.md), [decision 0005](../decisions/0005-rf-site-trained-trees.md), OQ-RF6 in [open-questions.md](../shared/open-questions.md), A23 in [questions-for-alex.md](../shared/questions-for-alex.md) |

The 2026-11-30 supervisor meeting recommended an external library for random forest training
instead of a from-scratch version, because subtle math errors are likely in a complex
algorithm. The key requirement is **composability**: we must save and load trees (JSON is
fine), so trees trained at different sites can be combined into one forest. The library should
also be widely used and maintained.

**Leading option: scikit-learn's `RandomForestClassifier`, run as a Python work function on
DCP's Pyodide worktime.** Python in the site work function is acceptable to the team
(2026-11-30). Nothing here is approved yet. Adding a dependency still needs a dependency table
entry, approval and a decision record ([policy](../shared/dependencies.md)).

## What a candidate must satisfy

| # | Requirement | Why |
|---|---|---|
| C1 | Runs inside a DCP work function on a site's worker: either the JavaScript worktime (bundled or inlined, no `require` at run time) or the Pyodide worktime (packages Pyodide ships) | [Shared work function constraints](../shared/implementation-plan.md#work-function-constraints) |
| C2 | Each tree can be exported as plain JSON, so a site returns its batch and the coordinator assembles trees from many sites | Composability; [0005](../decisions/0005-rf-site-trained-trees.md) |
| C3 | Trees convert to our [tree schema](implementation-plan.md#tree-json-schema), so the dependency-free JavaScript predictor runs them | R5: inference with few dependencies |
| C4 | Seedable, so a run is reproducible | [Seeded random numbers](implementation-plan.md#1-seeded-random-numbers) |
| C5 | Supports the settings we specify: trees, depth, minimum leaf size, features per split, bootstrap | [Candidate hyperparameters](implementation-plan.md#candidate-hyperparameters) |
| C6 | Binary classification with a vote or probability score (for ROC AUC) | Shared quality metrics |
| C7 | Permissive license, widely used, maintained, few transitive dependencies | [Dependency policy](../shared/dependencies.md) |

## Ranking

Usage numbers are from the npm and GitHub APIs on 2026-11-30. Pyodide versions are from the
[current Pyodide package list](https://pyodide.org/en/stable/usage/packages-in-pyodide.html)
(Pyodide 314.0.8). DCP workers may run an older Pyodide (see A23).

| Rank | Option | Runtime | Usage and maintenance | JSON trees (C2, C3) | Fit |
|---|---|---|---|---|---|
| **1** | **scikit-learn `RandomForestClassifier`** | Pyodide worktime (scikit-learn 1.8.0 in current Pyodide) | The standard random forest implementation. Very widely used, actively maintained, BSD-3-Clause | Each fitted tree exposes plain arrays in `estimator.tree_` (`children_left`, `children_right`, `feature`, `threshold`, `value`). A short function in the work function converts them to our schema. No extra export library needed | Best. Has every setting we specify: `n_estimators`, `max_depth`, `min_samples_leaf`, `max_features="sqrt"`, `bootstrap`, `random_state`, `class_weight`, and `predict_proba` |
| 2 | XGBoost, random forest mode (`num_parallel_tree`, one boosting round) | Pyodide worktime (xgboost 2.1.4) | Very widely used, maintained, Apache-2.0 | Native JSON model format | Leaves hold logit values, not class votes, and predictions add a base score and learning rate. Combining sites by voting needs a conversion step. Usable, but more awkward than scikit-learn |
| 3 | LightGBM, `boosting="rf"` | Pyodide worktime (lightgbm 4.6.0) | Widely used, maintained, MIT | `dump_model()` returns JSON | Same leaf-value caveat as XGBoost, and random forest mode needs bagging settings to be set correctly |
| 4 | `ml-random-forest` (ML.js) | JavaScript worktime | ~85,000 npm downloads a month, 63 stars. **No release since 2.1.0 (Jan 2022)**, last push Mar 2022. MIT. 6 dependencies (`ml-cart`, `ml-matrix`, `random-js`, three `ml-array-*`) | `toJSON()` and `load()`. Trees are in `baseModel.estimators`. The export also holds `indexes` (bootstrap row indexes), which must be stripped. Per-tree layout (from `ml-cart`) not checked | JavaScript fallback. Most used on npm, but unmaintained |
| 5 | `decision-tree` | JavaScript worktime | ~14,000 downloads a month, 219 stars, release Sep 2025, last push Apr 2026. MIT. 1 dependency (`lodash`) | `toJSON()` and `import()`. JSON shape not documented | Second JavaScript fallback. ES modules only; README admits weak input validation |

Ruled out:

| Option | Reason |
|---|---|
| YDF / Yggdrasil Decision Forests (Google) | Mature upstream (681 stars, active), but the JavaScript packages are early (`ydf-training` 0.0.1, 38 downloads a month), WebAssembly, and use YDF's own model format |
| `random-forest` (WASM, `zemlyansky`) | Binary model format only; 60 downloads a month; last release 2020 |
| `@fractal-solutions/xgboost-js` | Gradient boosting, not a random forest; 547 downloads a month |
| `machinelearn` | Last release 2019; pulls in TensorFlow.js |
| `forestjs`, `random-forest-classifier` | Last releases 2015 and 2014 |

## How scikit-learn would fit the design

- **Site training** runs in a Python work function on the Pyodide worktime. It loads the site's
  rows (see A23 on remote data), fits one `RandomForestClassifier` with `n_estimators = nTrees`
  and the other mapped settings, and converts each tree to our node schema.
- **What leaves the site** is the converted tree batch only: no rows, bootstrap indexes, or
  pickled model. Leaf class counts in `tree_.value` stay out unless we decide to keep them;
  our schema stores the majority class only.
- **Seeding.** Derive `random_state` per site from the run seed and site ID, in the coordinator,
  so the hand-written per-tree seed scheme is no longer needed.
- **Coordinator, export and prediction** stay in JavaScript, exactly as specified. The
  predictor needs no Python.
- **Known differences from the hand-written spec:** scikit-learn keeps drawing features when the
  first `max_features` give no valid split, chooses thresholds as midpoints its own way, and
  breaks ties its own way. Our spec already says matching scikit-learn is not a goal; with a
  library, its behaviour becomes the reference instead of our training math.

## Spike before choosing

Run these against scikit-learn first, and against `ml-random-forest` only if the Pyodide route fails:

- [ ] Deploy a Pyodide-worktime job from our JavaScript `dcp-client` coordinator that imports
      scikit-learn on a worker in our compute group, and record slice start-up time (C1, A23).
- [ ] Read site rows from the `localhost` data server inside the Python work function (A23).
- [ ] Train one site's batch on a seeded synthetic dataset twice and confirm identical output (C4).
- [ ] Convert `tree_` arrays to our node schema and check the JavaScript predictor gives the
      same predictions as `predict` on a held-out set (C2, C3, C6).
- [ ] Measure the batch size for the RF-T10 budgets (OQ-RF5).

Then write a decision record and dependency table entry for the winner.

## Background reading

Found through search results only and not yet read, so check what each one covers:

- [arXiv 2405.20738](https://arxiv.org/abs/2405.20738)
- [arXiv 2505.08085](https://arxiv.org/abs/2505.08085)

## Sources

- [Distributive: Suitability](https://distributive.network/suitability.html) (Pyodide with scikit-learn on DCP)
- [DCP on PyPI](https://pypi.org/project/dcp/) and [DCP Worktimes](https://willpringle.ca/blog/dcp/worktimes/) (`job.worktime`, Pyodide worktime)
- [Packages built in Pyodide](https://pyodide.org/en/stable/usage/packages-in-pyodide.html)
- [Random Forests in XGBoost](https://xgboost.readthedocs.io/en/latest/tutorials/rf.html), [XGBoost model IO](https://xgboost.readthedocs.io/en/latest/tutorials/saving_model.html)
- [LightGBM Booster API](https://lightgbm.readthedocs.io/en/latest/pythonapi/lightgbm.Booster.html)
- [ml-random-forest](https://github.com/mljs/random-forest), [decision-tree](https://github.com/serendipious/nodejs-decision-tree), [YDF](https://ydf.readthedocs.io/en/latest/py_api/RandomForestLearner/)
