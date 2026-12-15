# Remove the legacy opencode-review workflow and its references

## Why

agentic-beacon now uses the Conductor internal PR review service (`review_mode` enforced,
done in HARN-3636, the Wave 2 cut-over for agentic-beacon and agentic-librarian). The old
`pi-pr-review.yml` caller is already gone (commit 3d37d0d, PR #197). The disabled
`opencode-review.yml`, its prompt file and the docs that describe both bots are still in the
repo. They describe a review path that no longer runs.

## What Changes

- Delete `.github/workflows/opencode-review.yml`.
- Delete `.github/opencode-pr-review-prompt.md`. Its only reader is the deleted workflow.
- Remove the `## CI Bot Configuration` section from `AGENTS.md` (the `OPENCODE_REVIEW_MODEL`
  variable and the workflow).
- Rewrite the review-bot text in `docs/contributing/contribution-workflow.md` to say that
  Conductor's internal PR review service reviews each PR.
- Reword the historical "opencode-review" mentions in test docstrings and in two old
  `openspec/changes/` documents to "the review bot", so the ticket's grep check is clean.

## Impact

- CI: one disabled workflow file goes away. No running job changes.
- Docs: `AGENTS.md`, `docs/contributing/contribution-workflow.md`.
- Comments only: three unit-test files and two old change documents. No behaviour change.
- Out of scope: the shared files in `shadowsongs-hub/gh-actions-commons` (HARN-3645).
