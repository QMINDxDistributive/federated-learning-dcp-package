# Random Forest Library Candidates

| Field | Value |
|---|---|
| Owner | Unassigned |
| Status | Draft (first web search, 2026-11-30) |
| Last updated | 2026-11-30 |
| Related | [Implementation plan](implementation-plan.md), [dependency policy](../shared/dependencies.md), [decision 0005](../decisions/0005-rf-site-trained-trees.md), OQ-RF6 in [open-questions.md](../shared/open-questions.md) |

The 2026-11-30 supervisor meeting recommended an external library for random forest training
instead of a from-scratch version, because subtle math errors are likely in a complex
algorithm. The key requirement is **composability**: we must save and load weights (JSON is
fine), so trees trained at different sites can be combined into one forest. This page lists
candidates and what is still unverified. Nothing here is approved. Adding a dependency still
needs a dependency table entry, approval and a decision record
([policy](../shared/dependencies.md)).

## What a candidate must satisfy

| # | Requirement | Why |
|---|---|---|
| C1 | Runs inside a self-contained work function on a DCP worker (no `require` of packages at run time, so the code must be bundled or inlined) | [Shared work function constraints](../shared/implementation-plan.md#work-function-constraints) |
| C2 | Exports each tree as plain JSON, so a site can return its batch and the coordinator can assemble trees from many sites | Composability; [0005](../decisions/0005-rf-site-trained-trees.md) |
| C3 | Loads that JSON back, or at least lets us convert it to our [tree schema](implementation-plan.md#tree-json-schema) for the dependency-free predictor | R5: inference with few dependencies |
| C4 | Seedable, so a run is reproducible | Seeds in the [training math](implementation-plan.md#1-seeded-random-numbers) |
| C5 | Controls we already specify: trees, depth, minimum leaf size, features per split, bootstrap | [Candidate hyperparameters](implementation-plan.md#candidate-hyperparameters) |
| C6 | Binary classification with a vote or class-count output (for ROC AUC) | Shared quality metrics |
| C7 | Permissive license, few transitive dependencies, maintained | [Dependency policy](../shared/dependencies.md) |

## Candidates

What was read comes from each project's README or package page via a web search on
2026-11-30. "Not verified" means the page did not show it. Check the source before relying on it.

| Candidate | What it is | License | JSON save/load | Seed | Notes |
|---|---|---|---|---|---|
| [`ml-random-forest`](https://github.com/mljs/random-forest) (ML.js) | Random forest classifier and regressor in JavaScript, TypeScript types, part of the ML.js ecosystem. Version 2.1.0 seen | MIT | Yes: `toJSON()` and static `load()` | `seed` | Options include `nEstimators`, `maxFeatures` (number or fraction), `replacement`, and out-of-bag prediction. Not verified: dependency list, per-tree JSON layout, minimum leaf size option, vote or probability output |
| [`decision-tree`](https://github.com/serendipious/nodejs-decision-tree) (`serendipious`) | Decision tree, random forest and XGBoost for Node and browsers | MIT | Yes: `toJSON()`, then `new DecisionTree(json)` or `import()`. Exports hold structure only, not training data | `randomState` | `RandomForest(className, features, config)` with `nEstimators` (default 100), `maxFeatures` (`sqrt`, `log2`, number), `bootstrap`, `maxDepth`, `minSamplesSplit`. **ES modules only** (no `require`). The README admits weak input validation and possible silent failures. Not verified: minimum leaf size, dependency list |
| [`random-forest`](https://github.com/zemlyansky/random-forest) (`zemlyansky`) | C++ forest compiled to WebAssembly, with WebWorker multithreading | Not shown on the page | **Binary only** (`Uint8Array`), and only in sync mode | Not verified | Options include `nEstimators`, `maxDepth`, `maxFeatures`, `minSamplesLeaf`, `minInfoGain`. Binary models fail C2 and C3, and a WASM blob is a poor fit for a self-contained work function. Weakest fit |
| [Yggdrasil Decision Forests](https://www.npmjs.com/package/ydf-training) (`ydf-training`) | Google's decision forest library compiled to WebAssembly for Node and browsers | Not verified (the npm page returned 403) | Not verified | Not verified | Mature upstream, but WASM again, and the model format is YDF's own. Read its docs before ruling it in or out |
| [`@fractal-solutions/xgboost-js`](https://www.npmjs.com/package/@fractal-solutions/xgboost-js) | Pure JavaScript XGBoost with serialization | Not verified | Yes | Not verified | Gradient boosting, not a random forest. Boosted trees depend on each other, so they do not combine across sites the way independent trees do. Out of scope for [0005](../decisions/0005-rf-site-trained-trees.md) |

Also seen, not assessed: `machinelearn.js` (`toJSON` and `fromJSON` on its models, TypeScript),
`forestjs` (random forest with arbitrary weak learners), `automl-js` (decision trees and gradient boosting).

## What the JSON export contains

Read from the published type definitions on 2026-11-30, not yet from a real export.

- **`ml-random-forest`:** `toJSON()` returns `{ name: "RFClassifier", baseModel }`. `baseModel`
  holds `estimators` (the individual decision trees), plus `nEstimators`, `maxFeatures`,
  `replacement`, `seed`, `treeOptions`, `n` and **`indexes`**.
- **Strip `indexes` before anything leaves a site.** It lists the bootstrap row indexes for each
  tree, and the [privacy rule](implementation-plan.md#jobs-and-slice-contents) says bootstrap
  indexes never appear in responses, saved batches, logs or exports. Return only the trees,
  converted to our [node schema](implementation-plan.md#tree-json-schema).
- **Per-tree layout is unknown.** The trees come from `ml-cart`, and their JSON shape is not in
  the type file. Check that each node keeps the feature, threshold and leaf class we need.
- **`decision-tree`:** `toJSON()` and `new RandomForest(json)` or `import()` exist, but the
  README does not describe the JSON shape, so whether trees can be taken out one by one is unknown.

## Early read (not a decision)

1. **`ml-random-forest`** looks like the best first candidate: MIT, JSON round trip, seedable,
   a known ecosystem. **`decision-tree`** is the second, but ES-modules-only and the weak
   validation count against it.
2. The WASM options and XGBoost fail C1 to C3 on the information available.
3. The existing hand-written design in the [implementation plan](implementation-plan.md#training-math)
   stays as the fallback if no library passes the spike below. It is fully specified.

## Spike before choosing

Take the two leading candidates and, in a scratch directory, check each against C1 to C7:

- [ ] Bundle or inline the library into one self-contained function and run it inside a real
      DCP worker slice (C1). Record bundle size.
- [ ] Train one site's batch on a seeded synthetic dataset twice and confirm identical JSON (C4).
- [ ] Inspect the exported JSON. Can one tree be taken out, sent as a batch, and converted to
      our node schema (feature index, threshold, leaf class)? Does it keep class counts for
      leaves (C2, C3)?
- [ ] Check that a minimum leaf size and a depth limit can be set (C5), or write down the
      nearest equivalent and what it changes.
- [ ] Get a vote or probability score for ROC AUC (C6).
- [ ] List transitive dependencies, last release date and open issues (C7).
- [ ] Measure exported size for the RF-T10 budgets (OQ-RF5).

Suggested next step for the team: record the spike results here, then write a decision record
and dependency table entry for the winner, or confirm the hand-written fallback.

## Background reading

Federated random forest work that merges site-trained trees into a global forest, relevant to
the combining step in [decision 0005](../decisions/0005-rf-site-trained-trees.md):

Found through search results only and not yet read, so check what each one covers:

- [arXiv 2405.20738](https://arxiv.org/abs/2405.20738)
- [arXiv 2505.08085](https://arxiv.org/abs/2505.08085)
