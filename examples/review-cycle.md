# Example review cycle for a CSV export

This fictional example starts before the developer opens a PR. The record keeps its original name, `reviews/csv-export.md`, throughout the review.

## Review 1 — Reviewer — 2026-01-12

PR: none

**Checkout** `widget/export` on `feature/export`, based on `main`. Reviewed `a1b2c3d` with a clean working tree.

**Verdict** Changes requested.

### F1 — A comma in a name shifts later columns

**Fix before merging.** The export joins cells with commas at `src/export.ts:24`. An ordinary customer name such as `River, Inc.` occupies two columns. The accounting import then reads the wrong amount.

**Suggested remediation** Use the existing CSV writer and include a name containing a comma in the round-trip test.

### F2 — Empty results have no header

**Decision required.** At `src/export.ts:15`, the empty case returns zero bytes. Does the receiving system require column names even on days with no transactions?

**Verification** Static inspection only.

---

## Implementation response 1 — Implementer — 2026-01-12

Answers: Review 1

**Checkout** `widget/export` on `feature/export`, local changes on `a1b2c3d`.

- F1 — Addressed, pending independent verification. Switched to the CSV writer. The round-trip test passed with the quoted name.
- F2 — Not addressed this round. Awaiting the owner's decision.

---

## Owner decision — Recorded by implementer — 2026-01-12

F2 requires a header. The importer validates column names before checking for data. The owner authorized this change.

---

## Implementation response 2 — Implementer — 2026-01-13

Answers: Review 1

**Checkout** `widget/export` on `feature/export`, local changes on `a1b2c3d`.

F2 — Addressed, pending independent verification. The export now writes headers before iterating over results. The empty export test passed.

---

## Review 2 — Reviewer — 2026-01-13

PR: #42

**Checkout** `widget/export` on `feature/export`, reviewed `e4f5a6b` with a clean working tree.

**Verdict** Ready to merge.

| ID | Status | Assessment |
| --- | --- | --- |
| F1 | Resolved | Every row goes through the CSV writer. The test parses the emitted CSV and checks the original name and amount. |
| F2 | Resolved | The header is emitted before any data rows. The empty case now exercises the same path. |

The reviewer inspected both changes together. The implementer reported the test results. No further changes recommended.
