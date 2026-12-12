---
name: pr-review-follow-up
description: Use when the user says “review is back,” “check review,” “check PR review,” “address the review,” or asks to handle returned pull-request or merge-request feedback in any repository or supported hosting platform.
---

# PR Review Follow-up

## Overview

Use this skill to inspect the latest pull-request review state, address authorized feedback, and identify the next step when a review is positive. Treat the PR author, commit author, configured account, and reviewer as separate identities.

## Workflow

### 1. Identify the current review state

1. Resolve the repository and PR/MR from the active conversation or checkout. If more than one target is plausible, ask which one.
2. Read applicable repository instructions, contribution guidance, PR templates, issue acceptance criteria, and commit conventions. Do not carry another repository's policies into this one.
3. Use the available hosting-platform integration, CLI, or API to read the latest PR/MR head, review summaries, review requests, inline threads and their resolution state, required checks, and mergeability.
4. Confirm that feedback applies to the current head. Compare the referenced lines or commits with current changes before fixing anything; do not duplicate a change already present.
5. Report the current state accurately: changes requested, approved, commented, pending review, blocked by checks, or ready for the next step.

### 2. Triage feedback

Load `superpowers:receiving-code-review` before acting on review feedback. Classify each item:

| Feedback | Action |
| --- | --- |
| A concrete, in-scope request authorized by the current task | Check the assignment rule first (never make changes to a PR one is not assigned to; review does not mean make changes). If the PR is assigned to the account authorized to edit and the user explicitly instructed this change: inspect the surrounding code/docs, make the smallest correct fix, then verify it. Otherwise report the finding and stop. |
| A stale request already satisfied on the current head | Do not repeat the change. Confirm the current evidence and reply in the thread if authorized. |
| An ambiguous request or one that changes product behavior, architecture, or scope | Use `superpowers:brainstorming`; get the required design approval before implementing. |
| A defect with unclear cause | Use `superpowers:systematic-debugging` to establish the cause before editing. |
| A question or non-blocking suggestion | Answer or record it without silently expanding the PR scope. |
| A review marked approved with no actionable feedback | Follow “Positive review and merge” below. |

Use `superpowers:test-driven-development` for code behavior changes, and use `superpowers:verification-before-completion` before reporting a fix as complete. Follow the repository's test and verification requirements. Do not claim checks that were not run.

“Review is back” and “check review” mean inspect the current review and continue the review-follow-up task. **A review never authorizes making changes. Review does not mean make changes. Never make changes to a PR/MR one is not assigned to.** Non-blocking comments, suggestions, and approvals are findings to report to the user — not edits to make. The PR author/owner makes any edit, or the user explicitly instructs each specific change; only then make scoped fixes on their behalf, and only on a PR/MR assigned to the account authorized to edit. Before any push, review reply, review request, or other external write, confirm that the current task explicitly authorizes it. Invoking this skill also grants standing authorization to merge the target PR/MR when every condition in “Positive review and merge” is satisfied; do not ask for a second merge prompt.

### 3. Preserve identity and workspace state

Before every external write:

1. Recheck the hosting-platform account that will perform the write. Never rely on an account check from an earlier turn or assume that a tool uses the account named in the conversation.
2. Confirm the intended PR contributor identity separately from the reviewer and the hosting-platform account. Check the local Git author separately before creating a commit.
3. Do not change the saved active account or global Git identity. If the active account differs from the explicitly requested contributor, use an existing scoped credential only when the user authorized it and the platform supports using it without changing saved account selection. Otherwise stop and ask.
4. Never print or expose credential values.
5. Inspect the checkout status and stage only files for this PR. Preserve unrelated staged, modified, and untracked work; use an isolated worktree when necessary.

After a commit or external write, verify the resulting commit author, comment author, branch, or review-request target from the hosting platform. If an action was made under the wrong identity, tell the user, correct only the mistaken action when the platform allows it and authorization remains valid, then verify the correction. Never describe a reviewer-authored reply as if it came from the PR contributor.

### 4. Verify and communicate a fix

1. Review the complete PR diff and run the checks required by the repository and the change.
2. Follow the repository's commit format. Include an issue number when known and report actual verification results.
3. Push only the intended branch and only when authorized.
4. Reply to the specific review thread that raised the concern. A review request or notification is not a visible comment. Use a top-level PR/MR comment only when the feedback was a general review summary rather than an inline thread. In every follow-up comment, mention the reviewer with `@<reviewer-login>` so they are notified.
5. Request another review from the appropriate reviewer after updating the head when authorized. Verify the new head and pending review request.

### 5. Positive review and merge

Recheck the latest head before deciding to merge. Merge automatically, without asking the user again, only when all of these conditions are true:

1. The hosting platform reports the current head as approved with all required reviews.
2. No change request on the current head or unresolved blocking review thread remains.
3. Every required status check has passed; none is pending or missing.
4. Repository branch rules are satisfied, the PR/MR is not a draft, and the platform reports it mergeable.
5. The intended merge actor is authenticated and has merge permission. Use the configured account unless the user has specified another actor and authorized an existing scoped credential. Never change saved account selection to obtain permission.

If any condition is missing, failed, or uncertain, do not merge; report the exact blocker and next action. If all conditions pass, use the repository's documented merge method, otherwise the hosting platform's default method. If repository rules require a merge queue, add the PR/MR to that queue. Then verify the merged state, merge commit, and merge actor before reporting completion.

An explicit instruction not to merge overrides the standing authorization. Approval alone is insufficient without the other checks above.

## Example

The contributor is `Ari`, the reviewer is `Blair`, and the saved hosting-platform account is `Blair`. The user has authorized using Ari's existing scoped credential for this PR without changing the saved account. Before replying, verify the scoped identity; post the response to Blair's inline thread; then read the created comment and confirm it is authored by Ari. If the platform call would use Blair's account, do not make the call with that account.

## Common mistakes

- Treating a review request as if it were a visible response comment.
- Acting on a review summary without reading unresolved inline threads.
- Fixing stale feedback twice because its old commit is still displayed.
- Assuming the CLI account stayed the same between turns.
- Confusing the reviewer, contributor, commit author, and account that performs an API write.
- Treating approval as enough to merge when checks, review threads, branch rules, or permissions are not clear.
- Asking for a second merge prompt after every readiness gate has passed and this skill was invoked.
- Treating a review — even an approval or a non-blocking comment — as permission to push changes to the PR. Review does not mean make changes.
- Editing a PR that is not assigned to the authorized account because "the finding is verified", "the fix is small", or "the reviewer left it to the owner".
