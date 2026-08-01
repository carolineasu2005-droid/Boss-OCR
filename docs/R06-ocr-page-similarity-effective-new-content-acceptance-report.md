# R06 OCR Page Similarity & Effective New Content — Change 7 Independent Final Acceptance

## 1. Disposition

**R06 automated final acceptance: BLOCKED.**

This independent acceptance stopped on a reproduced production fail-open and
context-release defect. No production code, Schema, configuration, threshold,
algorithm, Store, Replay, Sidecar, page flow, default mode, dependency, build,
workflow, test fixture, or governed data was modified by this acceptance.

## 2. Required status separation

| Item | Status |
| --- | --- |
| R05 formal final Acceptance | **BLOCKED** — the formal 8x64 result remains 22.0040 ms p95 against the 20 ms gate. |
| R05 waiver status | **Satisfied through maintainer waiver** for the limited synthetic R06 integration prerequisite only. |
| R06 automated acceptance | **BLOCKED** by the R06 fail-open defect below. |
| Production activation | **NOT APPROVED**. R05 and R06 defaults remain disabled. |

The waiver is tracked at `docs/R05-change6-prerequisite-maintainer-waiver.md`.
It does not turn the formal R05 result into PASS and does not authorize a real
page or production record mode.

## 3. Git baseline and scope gate

- Branch: `main...origin/main [ahead 5]`.
- HEAD: `ce33f34df37b6bb123a8724571f37d5a784fa3e2`
  (`feat(ocr): integrate R06 replay and sidecar`).
- R05 implementation: `f02209c`; R05 stability corrective: `ac3d7d4`.
- R05 maintainer waiver: `c5ac8dc`.
- R06 Changes 2--5: `0e0deca`; R06 Change 6 baseline: `ce33f34`.
- `git diff --stat` was empty and `git diff --check` passed before the
  acceptance report was created. There were no tracked modifications.
- Pre-existing untracked files were `README.md`, `docs/project-review.zip`, and
  `venv-packages-before-reinstall.txt`. They were not changed; the zip and
  package list were not read.

The required design, TID, Change 1--6 reports, R05 final BLOCKED report, R05
stability corrective, waiver, and the R06 Builder/fail-open test entry points
were read before the stop condition was confirmed. The broader required code
and test audit was intentionally not completed after the stop condition.

## 4. Blocking production defect: summary fail-open and release

`CandidateOcrBuilder.finalize()` calculates `similarity_summary` before its
only surrounding `try` block (`ocr_candidate.py:743-755`), while the context
release is only reached in that later `try/except` or success path
(`ocr_candidate.py:784-786`). A summary exception therefore escapes and keeps
the candidate's retained screens and R06 evaluator alive.

Minimal synthetic reproduction (no Store, page, browser, screenshot, OCR
backend, log body, or run-data body):

```python
from unittest.mock import patch
from ocr_candidate import CandidateOcrBuilder
from ocr_records import CaptureStatus, CaptureType
from ocr_text import OCRItem

builder = CandidateOcrBuilder(
    "audit-run", 1, candidate_record_id="audit-candidate",
    similarity_mode="record",
)
builder.build_screen_record(
    (OCRItem("synthetic", 0.95, None),),
    capture_type=CaptureType.FORMAL_SCREEN,
    is_formal_screen=True, screen_index=1, screen_id="audit-screen",
)
with patch("ocr_candidate.recompute_similarity_summary",
           side_effect=RuntimeError("injected-summary")):
    builder.finalize(CaptureStatus.COMPLETED, end_reason="synthetic")
```

Observed result:

```text
RuntimeError injected-summary finalized=False retained=1 evaluator=True
```

This violates both frozen requirements:

1. `summary` must have an independent fail-open injection test; R03/R04/R05
   must remain available and the page flow must continue.
2. Candidate R06 context must be released on finalize, clear, and exception
   paths.

The existing R06 test coverage contains only the generic evaluator exception
test (`tests/test_ocr_similarity.py`), not a failing
`recompute_similarity_summary()` path. This is a production defect, not an
acceptance-test-only gap.

## 5. Stop boundary and unexecuted gates

Per the Change 7 stop rule, validation stopped immediately after the above
reproduction. The following items are **not accepted / not run by this final
acceptance**, rather than inferred from Change reports:

- Schema 1.0--1.3 matrix and nested/top-level conflict matrix;
- reference permutations and order-independence matrix;
- n-gram, SimHash, accounting, effective-new, UI, class, Builder, Store,
  JSONL, Replay, and Sidecar final audits;
- the remaining separate fail-open injections (reference, n-gram, SimHash,
  accounting, effective-new, Store, Replay, and Sidecar);
- page-behavior zero-impact spy matrix;
- R04/R05/R06 benchmarks, combined-path measurements, full unittest suite,
  compileall, and pip check.

Consequently this report makes no PASS claim about any of those sections,
including Store screen-digest lifecycle or the distinction between the R05
formal 8x64 fixture and combined R05/R06 benchmarks.

## 6. Design-boundary audit completed before stop

Read-only inspection confirmed the intended wiring at the point of failure:

- R06 is invoked only from `CandidateOcrBuilder` after R05 projection;
  disabled mode does not construct the evaluator.
- `R06_SIMILARITY_MODE` and `R05_AGGREGATION_MODE` remain `disabled` defaults.
- No production amendment was made to R03 exact hashing, R04 normalization, or
  R05 aggregation for this acceptance.

This limited observation cannot override the blocking fail-open defect and is
not a complete PASS of the broader boundary checklist.

## 7. Privacy and platform status

- Real candidate data: **NOT USED**.
- Windows real BOSS page: **NOT RUN**.
- macOS GUI/browser/package: **NOT RUN**.
- This acceptance did not read log or `data/ocr_runs` contents. It did not run
  tests after discovering the blocker, so no pre/post governed-data inventory
  comparison is claimed.

## 8. Required corrective and disposition

Open a separate Corrective for the production fail-open path. It must make a
summary calculation exception non-fatal to the existing candidate/page flow,
release R05/R06 candidate context on that exception path, and add a synthetic
injection regression proving the fixed warning/retention semantics without
recomputing or mutating R03/R04/R05 source results. It must not alter defaults
or activate record mode as part of the repair.

No corrective was implemented in this acceptance. A new independent R06
Change 7 acceptance must re-run the complete required matrix after that
Corrective is separately reviewed.

## 9. R07 and production decision

R07 design/implementation is **not released** from this acceptance because R06
automated acceptance is BLOCKED. R05/R06 production record activation remains
**NOT APPROVED**. This report does not claim real-page validation, production
record enablement, or an R05 formal Acceptance PASS.
