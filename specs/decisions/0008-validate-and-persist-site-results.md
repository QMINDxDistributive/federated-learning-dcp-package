# 0008: Validate and persist site results before aggregation

| Field | Value |
|---|---|
| Title | Validate and persist site results before aggregation |
| Status | Proposed |
| Date | 2026-11-29 |
| Owners | Ivan (review proposal) |
| Affects | [Runner contract](../shared/implementation-plan.md#public-api), [failure handling](../shared/implementation-plan.md#failure-handling), [shared test plan](../shared/test-plan.md), R8, R9, OQ10, OQ11 |

## Context

The prototype runner can retry transport failures, but it returns results before the
coordinator validates the track payload. It can also reject an entire round when one
site exhausts retries. Both tracks need valid results saved on arrival and explicit
outcomes for missing sites. A changed dataset may have the same row count and columns.

## Options considered

| Option | Benefit | Cost |
|---|---|---|
| Return the batch and then validate in the coordinator | Simple runner return value | Retry and persistence cannot act on the validity of each arrival |
| Validate and save each arrival before marking it accepted | Same retry and recovery behavior for both tracks | The runner needs a track validator and persistence callback |

## Decision

Use per-site outcomes in stable order. The coordinator provides the track validator and
persistence callback to the runner. The runner checks the response identity against its
job, validates and durably saves the first valid result, and retries only pending sites.
Pending sites are retried up to `maxRoundRetries` times, 3 by default to start with. A
matching, typed input error stops the run. The coordinator combines accepted results
under the track's participation rules.

A remote site binds the job to an immutable local snapshot using an opaque snapshot
ID. Reuse requires a confirmed snapshot and a matching fingerprint that covers the
computation inputs. A changed input invalidates dependent results and checkpoints.

## Consequences

- A late or duplicate response cannot overwrite an accepted result.
- RF can reuse independently computed batches. LR regenerates downstream training
  state if its preprocessing snapshot set changes.
- Storage location, access, and retention remain open in OQ11. Each track still owns
  its minimum participation and its payload and checkpoint schemas.
