---
name: pr-readiness-loop
description: Get one or more pull requests ready for human review by having the original coding agent verify and fix each branch, then a separate read-only agent review the exact verified commit. Use for draft PR blockers, regression checks, and fix-and-rereview loops, not for merging or deploying.
---

# PR Readiness Loop

Give each PR one coding owner and an independent reviewer. Reuse the original coding chat when possible. Separate chats for different branches keep ownership clear; independent branches can run in parallel. Follow the requested models and effort levels when available, and disclose substitutions.

## 1. Pin the work

Record the PR, ticket or acceptance criteria, current head SHA, target branch and base SHA, and known blockers. Check existing agent sessions and reviews before starting anything. For a stacked PR, review against its actual base and call out dependency and merge order. Keep drafts in draft while validating; do not trigger draft CI.

## 2. Have the original agent verify and fix

Send the coding agent the known blockers, user-facing behavior to prove, and scope of authorized changes. Ask it to:

- Reproduce each legitimate issue with safe fixtures. Test the real entry point people use, not only the helper that changed. Add focused regression tests and prove they catch the bug when practical. Check a control case for behavior that must stay unchanged.
- Collect evidence that fits the change: rendered output and matched before/after screenshots for visual changes; integration or replay evidence for data flows. Use synthetic or approved scrubbed data. Distinguish local renders, real client or device checks, and deployed acceptance. Never pass off one as another.
- Fix confirmed blockers narrowly. Push to the existing branch only if authorized; do not overwrite someone else's work. Return the exact tested head and base, tests and outcomes, artifact links, and anything still unverified.

## 3. Have a fresh agent review, read-only

Start a separate review chat after the tested commit is available. Give it the task, acceptance criteria, PR, exact head and base, and how to find the evidence. Have it form its own conclusion from the diff and real callers, not inherit the coding agent’s verdict. Use the user's review prompt if available. Otherwise cover:

1. What changed and how it affects a user.
2. Whether the implementation can be simpler without losing safeguards.
3. Correctness, compatibility, and failure paths.
4. Related work, overlapping changes, and stack dependencies.
5. Checks run or inspected on this commit, and gaps in coverage.
6. Whether the result meets the ticket and prevents recurrence.
7. Rollout, operational checks, and rollback concerns.

Require an explicit verdict: **ready for human review**, **changes needed**, or **blocked on evidence**. Each blocker needs a concrete trigger, impact, and code location. Keep optional cleanup separate. The reviewer does not edit code, push, post a GitHub review, approve, or merge.

## 4. Close the loop and hand off

Send confirmed blockers back to the coding owner, then have the reviewer recheck the new commit. New pushes invalidate the old verdict; a materially changed base or new credible finding also needs rechecking. If the same issue repeats or a prerequisite cannot be verified, stop and report what's missing instead of cycling.

Before handoff, verify the live PR still points at the reviewed head. Report the PR link, reviewed SHA, readiness, test evidence, and any remaining human review, CI, or rollout checks. A clean agent review means ready for a human, not approved, safe to deploy, or merged. Only mark the PR ready, request reviewers, start CI, or merge when separately authorized. If authorized to mark ready and watch CI, verify the new runs actually belong to that head.
