# 0007: Require site-local training data for DCP

| Field | Value |
|---|---|
| Title | Require site-local training data for DCP |
| Status | Proposed |
| Date | 2026-11-29 |
| Owners | Ivan (review proposal) |
| Affects | [Shared summary](../shared/summary.md), [implementation](../shared/implementation-plan.md#data-flow), [test plan](../shared/test-plan.md#data-locality-checks), both model tracks, R3, R6, R7, R10 and OQ12 |

## Context

[0001](0001-v0-1-send-data-with-slices.md) proposed sending public or synthetic rows in v0.1
DCP slices to bring up the compute loop. The [November 17 demo-spike run](0004-remote-data-on-site-laptops.md#end-to-end-test-2026-11-17)
demonstrated the site-local alternative with three machines and public BRFSS sample data.
Workers received a loopback URL through DCP, fetched rows on their own machines, and returned
logistic regression aggregates. Alex later clarified that DCP can see ordinary result payloads
in transit ([A18](../shared/questions-for-alex.md#trust-and-governance)).

0001 followed advice from Alex Salgo (Distributive), with Dan's agreement, to skip remote data
in v0.1. This record reverses that advice, so confirm it with Distributive before accepting
([A19](../shared/questions-for-alex.md#spec-review-follow-ups-2026-11-29)).

## Options considered

| Option | Benefit | Cost |
|---|---|---|
| Send public or synthetic rows in slices | Requires less worker setup | Creates a package path that bypasses the locality requirement |
| Require the demonstrated remote-data path | Same locality contract for every dataset and model | Requires a group and a local data endpoint for each site |

## Decision

Use remote data and one discrete job per site for every package DCP run, including runs on
public and synthetic fixtures. Attach each remote job to that site's explicit, distinct
compute group and require a matching site and snapshot at the worker. DCP receives a loopback
URL and round arguments, and returns only the result fields approved for the track. The
local development runner may read test fixtures in process and makes no DCP jobs.

## Consequences

- On acceptance, supersede 0001's proposed package scope and extend 0004's remote-mode
  design from the showcase to both tracks. The old inline demo command is a historical
  diagnostic for bundled public samples outside the package release and acceptance gates.
- If the DCP loop ships after the local release, R3 and R7 are first claimed when the
  remote gate passes. OQ13 still determines the first DCP release.
- Row locality applies independently of dataset sensitivity. Real hospital data also
  requires review of exported model information, result transport and access, site
  authorization, and data retention. The sample-data demo establishes none of those
  production approvals.
