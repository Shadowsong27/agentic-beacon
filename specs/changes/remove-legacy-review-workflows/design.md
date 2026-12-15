# Design: remove the legacy opencode-review workflow and its references

## Context

Verified on `origin/main` @ `3d37d0d`:

- `.github/workflows/pi-pr-review.yml` is already deleted (3d37d0d, PR #197, "now uses
  Conductor's internal PR review service (review_mode=enforced)").
- HARN-3636 (enforce native PR review for agentic-beacon, remove legacy secrets) is done.
  The ticket's wait condition is met.
- `.github/workflows/opencode-review.yml` still exists. Its header says it was replaced and
  is kept only for revert.
- `.github/opencode-pr-review-prompt.md` is read only by `opencode-review.yml:50` and named
  only by `docs/contributing/contribution-workflow.md:111`.
- `git grep -i -E "pi-pr-review|opencode-review|OPENCODE_REVIEW"` hits:
  - `AGENTS.md:183-193` (`## CI Bot Configuration`);
  - `docs/contributing/contribution-workflow.md:92-93` and `:99-111` (`## Review Bot`);
  - test docstrings in `libs/beacon/tests/unit/data/skills/contribute_warehouse/test_summarize_changes.py`,
    `libs/beacon/tests/unit/domains/warehouse/test_lint.py`,
    `libs/beacon/tests/unit/warehouse/test_contribute.py`;
  - `openspec/changes/fix-docs-adopt-does-not-auto-sync/proposal.md:3`,
    `openspec/changes/warehouse-lint-cli-for-ci/design.md:128`.

## Goals / Non-Goals

**Goals**
- `git grep -i -E "pi-pr-review|opencode-review|opencode-pr-review|OPENCODE_REVIEW"` on the
  branch returns nothing.
- Contributor docs describe the review path that runs today.

**Non-Goals**
- The shared files in `shadowsongs-hub/gh-actions-commons` (HARN-3645).
- Deleting the `OPENCODE_REVIEW_MODEL` GitHub repo variable. Nothing reads it after this
  change, so it is harmless. It is not a prerequisite.
- `openspec/legacy-specs/` (frozen). The grep shows no hit there.

## Decisions

**D1 — Delete the orphan prompt file with the workflow.** Its only reader is
`opencode-review.yml:50`. Leaving it creates a dead file that still names the old bot.
Follows the sibling pattern of HARN-3640 (agentic-conductor: remove the legacy
conductor-review workflow and every reference, "git grep is clean"). A2, cited by evidence.

**D2 — Remove the whole `## CI Bot Configuration` section from `AGENTS.md`.** Every line in
it configures the deleted workflow. No other bot config lives there. A2, evidence
`AGENTS.md:183-193`.

**D3 [planner-decided, H3] — Replace the docs text with a short pointer to the Conductor
review service.** In `contribution-workflow.md`, the "Opening a PR" bullet says the
Conductor internal PR review service reviews the PR and its findings should be addressed
before human review. The `## Review Bot` section shrinks to two or three sentences saying
the same, and that no review workflow lives in this repo. Wording copies commit 3d37d0d.
Rejected: deleting the section (contributors lose the fact that a review bot runs);
describing the Conductor service in detail (that belongs to the agentic-conductor docs and
would drift). Do not name the `<!-- pi-pr-review -->` comment marker: whether the Conductor
service keeps it is not this repo's contract.

**D4 — Reword the historical bot name in comments and old change documents.** The ticket's
done-when is a clean `git grep`. Replace "opencode-review" with "review bot" (for example
"Regression for review bot PR #156 finding M2") and keep the PR and finding ids so the
history stays traceable. Text-only. `openspec/changes/` documents are not frozen (only
`openspec/legacy-specs/` is). A2, cited by the ticket's done-when.

## Reuse

Searched: `git grep -i -E "pi-pr-review|opencode-review|opencode-pr-review|OPENCODE_REVIEW"`
and `git ls-tree origin/main -- .github`. None found to reuse: this change only deletes and
rewords. No new element is added.

## Tests

No new or changed tests. The test-file edits change docstrings only. Proof is `pytest`
(unit) passing and the grep in task 3.1.

## Risks / Trade-offs

**R1 — A repo guard or CI check references the workflow file.** -> Checked: `repo-guards.yml`,
`ci.yml` and `ci-precommit.yml` do not name it (grep above). Task 3.1 re-runs the grep.

## Open Questions

None.
