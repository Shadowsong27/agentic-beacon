<!-- opsx:tdd-header:begin -->
## Test rule for this change

A test case (TC) in this file names a behaviour that must hold. It is not a request for a new test function.

1. Before you write a test, find the tests that already drive the same code. Extend one, or add a parametrize row.
2. Write a new test function only for a behaviour that no existing test fails on.
3. See each new test fail without your change. A test that passes before the change proves nothing.
4. Cover every TC: with a new test, with an extended test, or with a note under the task, `covered by <test name>`.
5. State two numbers in the pull request: new unit test functions and added source lines. Above 5 new tests and above 1 test for each 10 added source lines, state the reason.
6. A task on a Makefile, a prompt, a document, a preset or a migration gets no unit test. Its proof is the command in its Validation line, run and quoted in the pull request.

The `testing` context has the full rules. It wins over any other test instruction in this file.
<!-- opsx:tdd-header:end -->

<!-- opsx:repos-table:begin -->
## Repositories & Branches

| Repo | Path | Branch | Role |
|------|------|--------|------|
| `agentic-beacon` | `~/Code/agentic-beacon` | `feat/remove-legacy-review-workflows` | Code changes — delete the opencode-review workflow and prompt; fix docs and comments |
| `gh-actions-commons` | `shadowsongs-hub/gh-actions-commons` | `main` | Not involved — the shared pi-pr-review.yml is removed by HARN-3645 |
<!-- opsx:repos-table:end -->

## 1. Remove the workflow and its prompt

<!-- opsx:phase-summary:1:begin -->
**Goal**: Delete the disabled opencode-review workflow and the prompt file only it reads.
**Input**: origin/main with .github/workflows/opencode-review.yml and .github/opencode-pr-review-prompt.md present.
**Output**: Both files deleted.
**Validation**: git ls-tree -r --name-only HEAD -- .github lists neither file.
<!-- opsx:phase-summary:1:end -->


- [x] 1.1 Delete `.github/workflows/opencode-review.yml` (proposal; design D1)
- [x] 1.2 Delete `.github/opencode-pr-review-prompt.md` (design D1)

## 2. Fix docs and comments

<!-- opsx:phase-summary:2:begin -->
**Goal**: Remove every remaining mention of the legacy review bots.
**Input**: Phase 1 done.
**Output**: AGENTS.md, contribution-workflow.md, three test files and two old change documents no longer name the legacy bots.
**Validation**: The grep in task 3.1 prints nothing.
<!-- opsx:phase-summary:2:end -->


- [x] 2.1 Remove the `## CI Bot Configuration` section and its trailing `---` separator
      from `AGENTS.md`, leaving one separator between the neighbouring sections (design D2)
- [x] 2.2 In `docs/contributing/contribution-workflow.md`, rewrite the "Opening a PR" review
      bullet and the `## Review Bot` section to name the Conductor internal PR review
      service, with no reference to either workflow, the prompt file or the
      `<!-- pi-pr-review -->` marker (design D3)
- [x] 2.3 Reword "opencode-review" to "review bot" in the docstrings of
      `libs/beacon/tests/unit/data/skills/contribute_warehouse/test_summarize_changes.py`,
      `libs/beacon/tests/unit/domains/warehouse/test_lint.py` and
      `libs/beacon/tests/unit/warehouse/test_contribute.py`, keeping the PR and finding ids (design D4)
- [x] 2.4 Reword the same mention in `openspec/changes/fix-docs-adopt-does-not-auto-sync/proposal.md`
      and `openspec/changes/warehouse-lint-cli-for-ci/design.md` (design D4)

## 3. Verify

<!-- opsx:phase-summary:3:begin -->
**Goal**: Prove the ticket's done-when and that no test broke.
**Input**: Phases 1 and 2 done.
**Output**: Clean grep and a passing unit suite.
**Validation**: Both commands in tasks 3.1 and 3.2 succeed.
<!-- opsx:phase-summary:3:end -->


- [x] 3.1 Run `git grep -n -i -E "pi-pr-review|opencode-review|opencode-pr-review|OPENCODE_REVIEW" -- . ':!specs/'`
      and confirm it prints nothing (design Goals, R1)
<!-- opsx:tdd:3.1:begin -->
  - **Input**: git grep -n -i -E "pi-pr-review|opencode-review|opencode-pr-review|OPENCODE_REVIEW" -- . ':!specs/'
  - **Expected Output**: No output; git grep exits 1 (no match).
  - **Validation**: Zero matching lines.
<!-- opsx:tdd:3.1:end -->
- [x] 3.2 Run `pytest -m "not integration"` from the repo root and confirm it passes
<!-- opsx:tdd:3.2:begin -->
  - **Input**: pytest -m "not integration" (from the repo root)
  - **Expected Output**: Exit code 0, zero failures.
  - **Validation**: Zero failed tests, zero collection errors.
<!-- opsx:tdd:3.2:end -->

<!-- opsx:metadata:begin -->
---

## Enhancement Metadata

**Enhanced**: 2026-12-15
**Methodology**: Spec-Driven Development + TDD
**Enhancements Applied**:
- TDD Workflow Header
- Repositories & Branches table
- Phase summaries (Goal/Input/Output/Validation)
- Task-level TDD criteria on 2 task(s)
- 0 test case(s) across complex tasks
- 0 task(s) flagged [MANUAL] (blocking pause)
- 0 task(s) flagged [MANUAL-DEFER] (non-blocking)
- 0 task(s) flagged [OPS]
- 0 task(s) routed to Cross-Repo Follow-ups

**Status**: Ready for implementation.
<!-- opsx:metadata:end -->
