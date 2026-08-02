# R06 OCR Page Similarity / Effective-New — Change 7 Independent Final Acceptance

Date: 2026-08-02
Scope: independent synthetic acceptance rerun after the consolidated Store
ownership corrective. This is not a corrective implementation session.

## 1. Decision

**R06 automated final acceptance: BLOCKED.**

The rerun found one new stable production Store ownership defect,
`R06-AUDIT-002`. Per the Change 7 rule, no production code was changed. The
remaining safe matrices were nevertheless run in fresh synthetic processes and
`TemporaryDirectory` instances. Their passing results do not override this
blocker.

## 2. Git baseline and scope gate

| Item | Result |
| --- | --- |
| Branch / HEAD | `main...origin/main [ahead 10]` / `3d14276d042693eef9d011cb1e77d9dde8830289` |
| R05 implementation | `f02209c` |
| R05 waiver | `c5ac8dc`, Git-tracked |
| R06 Changes 2--5 | `0e0deca` |
| R06 Change 6 | `ce33f34` |
| Summary fail-open corrective | `a9674d8` |
| Digest lifecycle corrective | `4325b1f` |
| Ownership corrective commit | **none: the corrective is staged but not committed** |

The worktree contains staged changes to `ocr_store.py`, `simple_brush.py`,
three tests, and two corrective reports, plus the pre-existing untracked
`README.md`, `docs/project-review.zip`, and
`venv-packages-before-reinstall.txt`. This violates the required clean,
auditable Change 7 baseline and is an independent acceptance gate blocker.
`git diff --check` is clean only for the unstaged diff; both
`git diff --cached --check` and `git diff HEAD --check` report four trailing
whitespace findings in the two staged corrective reports. No user file was
cleaned, staged, committed, pushed, tagged, or otherwise changed by this
acceptance except this report.

## 3. R05 prerequisite and production status

| Item | Status |
| --- | --- |
| R05 formal final Acceptance | **BLOCKED** (historical strict tail: `22.0040 ms > 20 ms`) |
| R05 prerequisite | **Satisfied through maintainer waiver** |
| R06 automated Acceptance | **BLOCKED** |
| R05 / R06 defaults | `disabled` / `disabled` |
| R07 | Not released |
| Real-page record activation | **NOT APPROVED** |

The waiver does not make R05 formal Acceptance PASS.

## 4. Production defect

### R06-AUDIT-002 — trusted owner is not bound to the candidate being written

Severity: **P1**. Location: `JsonlOcrRecordStore.save_candidate()`.

The new Store-owned index correctly stops an unverified embedded screen from
selecting cleanup ownership. However, when the caller supplies the trusted
Builder owner, the Store does not require that owner to equal the document's
`candidate_record_id`. A self-consistent document B with B's saved screen is
therefore accepted while the declared terminal owner is A.

Minimal synthetic reproduction, in a fresh `TemporaryDirectory`:

1. Build and save one valid record-mode screen for A and one for B.
2. Call `save_candidate(document_B, owner_candidate_record_id="candidate-a")`.
3. Observe `True`, one B candidate JSONL line, A released, and B's digest and
   ownership-index entry retained.

Observed terminal state:

```text
save_B_as_owner_A=True
digest keys=[('run-test', 'candidate-b', 'candidate-b-screen-1')]
ownership keys=[('run-test', 'candidate-b')]
candidate_lines=1
```

Required contract: reject this mismatched terminal call, write no candidate
line, release only trusted owner A, preserve B, and allow B to be finalized
later. The current behavior can write a candidate under the wrong trusted
terminal context and leaves B lifetime state until a later B finalize or
`close()`. It is not a real-page issue and does not expose OCR body text, but
it breaks the Store ownership boundary and can create cross-candidate retained
state.

Common root cause: incomplete binding between the new Store-owned cleanup
owner and the candidate document being persisted. It is related to, but not a
repeat of, the repaired `R06-AUDIT-001` inference flaw.

Required corrective: narrowly bind a supplied owner to the document identity
before candidate validation/write, add the A-owner/B-document self-consistent
matrix and continuation assertions, then commit it separately. Do not relax
identity/digest validation, globally clear state, or enable record mode.

## 5. Completed PASS evidence (non-blocking matrices)

| Area | Evidence / result |
| --- | --- |
| Schema, reference, n-gram, SimHash, accounting, effective-new, UI/class | Existing synthetic matrices rerun in the 690-test discovery suite: PASS |
| Builder/finalize and prior summary fail-open | Candidate A exception then B continuation, summary fallback, and context release tests: PASS |
| Store lifecycle already covered | 4 x 1000 success/digest/identity/append terminal-path test: PASS for its covered matrix; `close()` idempotent |
| Replay and Sidecar | Schema 1.0--1.3, strict/tolerant replay, source immutability, exclusive sidecar and deterministic-order tests: PASS |
| Page isolation | Synthetic spy/mock disabled/record/error paths: PASS; static search found no R06 field used for scrolling, stop, switching, rule, favorite, forward, refresh, next, or ESC control |
| Production call sites | Only production caller is `simple_brush.py`; it passes `builder.candidate_record_id`. Store fallback requires document/embedded-screen agreement. The missing owner/document binding remains the blocker above. |
| Defaults | `R05_AGGREGATION_MODE` and `R06_SIMILARITY_MODE` are `disabled`: PASS |
| Compile / dependency | `compileall -q` and `pip check`: PASS |

## 6. Performance and determinism

- Full discovery: **690 tests, OK**.
- R04 benchmark: all eight scenarios deterministic; 500-box maximum p95
  17.9548 ms and peak 999.02 KiB.
- R05 benchmark: `required_performance_gates_pass=true`; frozen
  `8x64_unique_pure` p95 16.5298 ms (limit 20 ms), record projection p95
  23.2128 ms (limit 30 ms).
- R06 benchmark: `required_performance_gates_pass=true`; 20k p95 values
  8.0542 / 12.4037 / 7.3442 ms (all <= 15 ms), 8-adjacent p95 15.5767 ms
  (<= 100 ms), maximum peak 592.38 KiB (< 16 MiB).
- Combined synthetic 8-screen R05+R06 builder p95 7.8013 ms; replay p95
  5.0407 ms; sidecar p95 18.8326 ms. The frozen TID defines no additional
  combined hard gate.

No determinism, linearity, or memory-release failure other than
`R06-AUDIT-002` was found in the completed synthetic checks.

## 7. BLOCKED and NOT RUN

| Status | Item / reason |
| --- | --- |
| BLOCKED | R06 final automated Acceptance: `R06-AUDIT-002` P1 and dirty/uncommitted corrective baseline |
| BLOCKED | Store trusted-owner matrix: self-consistent B document under trusted A owner is accepted |
| NOT RUN | Windows real BOSS page: prohibited; no activation authorization |
| NOT RUN | Real candidate data: prohibited; synthetic fixtures only |
| NOT RUN | macOS GUI/browser/package validation: outside this Windows synthetic acceptance |

No other required synthetic matrix was skipped merely because the defect was
found. No real log or run-data body was read; all direct reproducers used
temporary directories.

## 8. Disposition

R06 cannot proceed to R07 and real-page production recording is **NOT
APPROVED**. First complete a separate, committed corrective for
`R06-AUDIT-002`, clean the corrective-report whitespace and worktree baseline,
then rerun Change 7 from a new independent baseline. This report must not be
used as a PASS substitute.
