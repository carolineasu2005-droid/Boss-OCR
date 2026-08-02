# R06 OCR Page Similarity / Effective-New — Change 7 Independent Final Acceptance

Date: 2026-08-02
Scope: independent acceptance rerun after Store Screen-Digest Lifecycle
Corrective. This is not a corrective implementation session.

## 1. Decision

**R06 automated final acceptance: BLOCKED.**

The rerun found a new production Store lifecycle defect during the explicitly
required run/candidate/embedded-screen identity-mismatch audit. Per the Change
7 stop rule, no production code was changed and the remainder of the execution
matrix was not run after this finding. This report supersedes the prior blocked
report only as the current acceptance record; it does not turn any prior status
into PASS.

## 2. Git baseline and scope gate

| Item | Value |
| --- | --- |
| Branch | `main...origin/main [ahead 9]` |
| HEAD | `4325b1f4c128c66db60b736362ec3aff7868d4fb` |
| Current commit | `4325b1f fix(ocr): release screen digests on store failure` |
| R05 implementation | `f02209c` |
| R05 waiver | `c5ac8dc`, Git tracked |
| R06 Changes 2--5 | `0e0deca` |
| R06 Change 6 | `ce33f34` |
| Summary-finalize corrective | `406f315` / `a9674d8` |
| Previous blocked Change 7 baseline | `95b1ffd` |

`git diff --stat` and `git diff --check` were clean at the start. No tracked
worktree modification existed. Existing untracked `README.md`,
`docs/project-review.zip`, and `venv-packages-before-reinstall.txt` were left
untouched. The acceptance itself changed only this report; no production code,
schema, configuration, threshold, dependency, workflow, or test was edited.

## 3. R05 prerequisite and activation status

| Item | Status |
| --- | --- |
| R05 formal final Acceptance | **BLOCKED**; historical strict tail was `8x64_unique_pure p95 = 22.0040 ms`, gate 20 ms. |
| R05 prerequisite | **Satisfied through maintainer waiver**. |
| R06 automated acceptance | **BLOCKED**. |
| R05/R06 production defaults | `disabled`. |
| Production activation | **NOT APPROVED**. |
| R07 | **Not released**. |

This report does not state that R05 formal Acceptance passed, that a real page
was verified, or that record mode is enabled.

## 4. Blocking Store identity-mismatch reproduction

The Store corrective changed cache keys to
`(run_id, candidate_record_id, screen_id)` and released keys inferred from
the candidate document's embedded screens. That succeeds for normal,
digest-mismatch, and append-failure paths, but it leaves an ownership hole when
the document is for this Store's candidate and its embedded screen carries a
different candidate identity.

Synthetic `TemporaryDirectory` reproduction:

1. Construct a valid record-mode candidate A and save A's screen.
2. Preserve document run ID and candidate ID as A, but replace only the
   embedded screen's `candidate_record_id` with B.
3. Call `save_candidate()`.

Observed result:

```text
screen_saved=True
candidate_saved=False
digests_after_identity_failure=1
retained_keys=(('run-test', 'candidate-a', 'candidate-a-screen-1'),)
candidate_lines=0
```

The candidate correctly fails strict JSONL identity/digest validation and does
not write a candidate line. It also does not delete B's cache. However,
`_candidate_screen_digest_keys()` returns no A key because it derives the
cleanup keys from the forged embedded screen; the already cached A key is left
in `_saved_screen_digests`. Repeating this boundary failure for distinct
candidates can grow the mapping without bound.

This violates the required behavior for mismatched `run_id`,
`candidate_record_id`, or embedded-screen identity: do not delete another
candidate's cache **and** do not create unbounded retained entries. It is a
production defect in `JsonlOcrRecordStore.save_candidate()` lifecycle cleanup.

## 5. Required independent Corrective

Open a new narrow Corrective. It must preserve strict digest/JSONL validation,
the existing `False` result, and no candidate write, while releasing only
unambiguously Store-owned keys for the terminal candidate invocation. It must
test document/run/candidate/embedded-screen identity disagreement in addition
to normal success, digest validation failure, append failure, 100 repeated
failures, A/B isolation, one/eight screens, out-of-order screens, missing and
duplicate IDs, and idempotent `close()`.

The corrective must prove that a forged A document cannot remove B's key and
that A's own cached keys cannot accumulate. It must not solve the issue with a
global cache clear, relaxed JSONL comparison, changed persistence format, or
production-record activation.

## 6. Design and schema audit status

Before the blocker was found, source inspection reconfirmed the following
implementation boundaries: R03 persisted exact hashes are read rather than
recomputed; R06 uses the existing R04 comparison text and R05 projections;
`similarity_result` is the nested screen authority with top-level compatibility
projection; candidate summary is recomputed from screen results; and the R06
default is `disabled`. Static field-use search found R06 fields in evaluator,
Builder, Store, Replay, Sidecar, and record projection paths, not in scrolling,
stopping, candidate switching, favorite/forward, or rule-match decisions.

Schema 1.0--1.3, additive-field, invalid-enum/warning, null/false/zero,
Unicode, identity, nested/top-level, and manifest/recoverability coverage is
present in the committed record/replay tests. This current acceptance does not
mark those suites passed because the mandatory full run was stopped by section
4.

## 7. Reference, similarity, accounting, and classification status

Source inspection confirms the frozen implementation uses formal previous-index
or explicit references rather than container or JSONL ordering; character
multiset Dice for n=(2,3,4) with 0.20/0.30/0.50 renormalized available weights;
and 64-bit SHA-256-first-eight-byte big-endian SimHash with short-text fallback.
The text-length guard precedes n-gram and SimHash construction. R05 partition
counts remain the accounting authority; ratios share the count denominator;
uncertain remains conservative; and R06 v1 does not output split/merge
artifacts. The frozen effective-new, short-text, UI-evidence, comparison-class,
and cross-layer-conflict contracts remain unchanged.

Their synthetic golden, reference, accounting, effective-new, UI, and class
matrices were not rerun to completion in this acceptance after the Store
blocker, so they contribute no PASS decision here.

## 8. Builder, Store, Replay, Sidecar, and fail-open status

The committed summary-finalize Corrective (`a9674d8`) remains in the baseline.
Its outer finalize release boundary, one-call primary summary path, fixed
content-free warning, count-only fallback, and candidate-A-to-B continuation
are documented and have not been modified. The new Store blocker is separate:
it occurs after a Store screen save and does not alter R03/R04/R05 or screen
R06 values.

Existing tests cover single evaluator entry through `CandidateOcrBuilder`, R05
before R06, Store non-recomputation, screen/candidate JSONL equivalence,
online/Replay equality, strict/tolerant Replay, and Sidecar source immutability.
Reference, n-gram, SimHash, accounting, effective-new, summary, Store, Replay,
and Sidecar fail-open injection coverage likewise exists in the committed test
suite. Full re-execution and the required per-field Replay/Sidecar evidence are
**NOT COMPLETED in this acceptance** because section 4 requires a stop.

## 9. Page behavior, determinism, and release status

Existing synthetic spy/mock tests cover disabled, record, evaluator-error, and
Store-error behavior without changing OCR, screenshots, load checks/retries,
scrolling, waits, candidate switches, focus, refresh, rules, favorite/forward,
next candidate, ESC, runtime, or stop behavior. No real page was run here.
The new retained digest is not a page-control-flow change, but it is a bounded
context/release failure and therefore blocks R06 nevertheless. The required
full determinism, context/reference-release, and Store lifecycle re-run is
**NOT COMPLETED** pending the Corrective.

## 10. Performance and test status

No benchmark fixture or threshold was changed. The mandated ten-module
unittest run, discovery run, R04/R05/R06 benchmarks, compileall, and `pip
check` were deliberately **NOT RUN after the blocker**. Running them after an
identified production lifecycle defect would not permit an Acceptance PASS and
would violate the required immediate-stop handling. Consequently no new R05
performance status is inferred; R05 formal Acceptance remains BLOCKED and its
waiver remains the limited automated prerequisite.

## 11. Privacy and platform status

Only a synthetic temporary reproduction was run. No real BOSS page was opened
and no candidate data was used or read. Metadata-only start inventory was:

| Location | Metadata |
| --- | --- |
| `logs/simple_brush.log` | 7,372,745 bytes; mtime `2026-08-01T15:15:54.4076423+08:00`; SHA-256 `1BE253B07B246AA1B9F3F207F5C22876FA8116A13DA13959221ECCC2AC62AF96` |
| `data/ocr_runs` | empty file inventory |

No log or data body was read. The end metadata-only check exactly matched the
start inventory above; no privacy/data-file mutation was observed.

- Windows real BOSS page: **NOT RUN**.
- Real candidate data: **NOT USED**.
- macOS GUI/browser/package: **NOT RUN**.

## 12. Remaining risk and disposition

The explicit identity-mismatch retention defect leaves R06 automated final
acceptance **BLOCKED**, R07 not released, and real-page production recording
**NOT APPROVED**. After a separately committed Corrective, rerun the entire
Change 7 matrix from a fresh Git and metadata baseline; do not reuse this
report's partial evidence as a PASS substitute.
