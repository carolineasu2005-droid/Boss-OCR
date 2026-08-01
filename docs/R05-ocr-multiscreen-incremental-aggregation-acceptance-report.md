# R05 OCR Multi-screen Incremental Aggregation — Change 7 Blocking Audit

## Report information

- Date: 2026-08-01
- Branch: `main`
- HEAD: `cd5d96c731caed07f7b841c437b2ee9f5086ffd0`
- Scope: Change 7 acceptance only; no production source was changed.
- R05 version: `r05-v1`
- R05 config version: `r05-config-v1`
- R05 config digest: `047ec8c40aab9b28ed3a7a6a63695f416677e1a73c25f3c398d77eca3b31ff7a`
- Schema writer target: `1.2.0`

## Blocking result

Change 7 is **blocked**.  The first required R05 synthetic performance command
was run from the repository root:

```powershell
.\venv\Scripts\python.exe -m tests.benchmark_r05_aggregation
```

The benchmark is deterministic in its synthetic inputs (seed `20260801`),
does not invoke OCR, screenshots, pages, Store writes, network access, or
persist synthetic body text, and separates timing from `tracemalloc`.

The `8x64_unique` pure `CandidateDocumentAggregator.add_screen` + `finalize`
scenario ran 25 timed iterations after warmup and reported:

| Metric | Observed | Acceptance limit | Result |
| --- | ---: | ---: | --- |
| p95 | 123.0867 ms | 20 ms | failed |
| peak additional memory | 693.38 KiB | 32 MiB | passed |
| deterministic result | true | true | passed |

This is a production performance defect under the approved R05 acceptance
contract.  Per Change 7, no production code was changed and no remaining
acceptance commands were used to claim a pass.

## Minimal corrective Change

A separately approved corrective change must profile and reduce the bounded
historical/exact aggregation cost on unique 8x64 inputs, without changing R05
thresholds, expanding matching scope, weakening fail-open behavior, or adding
cross-candidate state.  It must add a regression benchmark/test for this exact
scenario, then rerun Change 7 from the beginning.

## Partial benchmark evidence

The same benchmark invocation also observed the following non-blocking rows;
they do not override the failed primary gate:

| Scenario | p95 |
| --- | ---: |
| 8x64 exact 50% | 16.1498 ms |
| 8x64 exact 90% | 13.8671 ms |
| complete screen duplicate | 14.7170 ms |
| one new line per screen | 14.4646 ms |
| single-screen fuzzy 1→1 | 1.3765 ms |
| single-screen fuzzy 1→2 | 2.3151 ms |
| single-screen fuzzy 2→1 | 2.3870 ms |
| 8x256 maximum | 66.9852 ms |
| 8x64 record build + aggregation | 21.5506 ms |

The benchmark also reported `determinism_100=true`,
`reference_release_100=true`, and
`disabled_does_not_construct_aggregator=true`.

## Layered conclusion

| Layer | Conclusion |
| --- | --- |
| pure implementation | blocked — 8x64 unique performance gate failed |
| automated integration | not evaluated after blocking gate |
| synthetic performance | failed |
| record-mode automated validation | not evaluated after blocking gate |
| default-disabled regression | not evaluated after blocking gate |
| real Windows shadow | not executed |
| production record default | blocked |
| formal production record | blocked |
| default disabled | retained; benchmark constructor spy passed |

## Deferred and prohibited work

- No real BOSS page or real candidate shadow was run.
- No AI interface, AI payload, R06, or R07 was implemented.
- No production code, configuration, dependency, data, or real log was changed.
- No staging, commit, push, tag, or Release was created.

Change 7 stops at this blocking audit.  The full acceptance report must be
completed only after the corrective change is approved and the failed gate
passes.
