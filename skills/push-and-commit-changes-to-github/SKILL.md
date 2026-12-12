---
name: push-and-commit-changes-to-github
description: Commit and push repository changes to GitHub with an informative commit message. Use when the user says "push and commit changes to github", "commit and push", "push everything to GitHub", or asks Codex to stage, commit, and push local changes while ensuring the commit message describes the actual changes.
---

# Push And Commit Changes To Github

## Workflow

1. Inspect the repository state with `git status --short --branch`.
2. **Identity gate (mandatory, before staging anything).** Verify the commit identity matches the contributor the user declared (default on this machine: `YodHeVauHe` / `mugharold@gmail.com`):
   - Run `git config user.name` and `git config user.email` (effective values). They must match the declared contributor.
   - Check for a repo-local override: `git config --local --list | grep '^user\.'`. If a local override sets a different identity than the declared contributor, STOP and ask the user; never commit through it and never delete it silently.
   - If a global pre-commit identity hook blocks the commit, that is the rule working: fix the identity or ask the user; never bypass the hook.
3. Review the actual changes before staging:
   - Use `git diff --stat` for the file-level summary.
   - Use targeted `git diff -- <path>` or file reads for meaningful modified, deleted, or untracked files.
   - Use `git diff --cached --stat` and `git diff --cached` if anything is already staged.
4. If the branch is behind the remote, fetch or pull only as needed to make the eventual push succeed. Prefer preserving local work and do not use destructive reset or checkout commands unless the user explicitly asks.
5. Run relevant verification when practical for the changed surface. If verification is skipped, record why in the commit message.
6. Stage all requested changes. For "all changes", include modified, deleted, and untracked files.
7. Create a multi-line commit message that always describes the actual changes:
   - Subject: concise summary of the main change.
   - Body: bullets covering each meaningful file area or behavior change.
   - Verification: commands run and their results, or "Not run" with a reason.
8. Push the commit to the current upstream. If there is no upstream, identify the current branch and push with `git push -u origin <branch>`.
9. Report the commit hash, pushed branch, and verification result to the user.

## Commit Message Standard

Never create vague commit messages such as `update`, `changes`, or `fix stuff`.

**Never add trailers.** Do not invent an author, an email, or any `Co-authored-by` / `Signed-off-by` / Cursor co-author line. The commit message is only subject + body (+ verification). If a hook or the environment injects a co-author trailer, strip it before pushing (amend the message locally if the commit has not been pushed yet; if already pushed, ask before rewriting history).

Use this structure:

```text
Subject: concise summary of the main change

Changes:
- Describe the first concrete behavior or file-area change.
- Describe the second concrete behavior or file-area change.
- Mention any pre-existing or user-provided changes included in the commit.

Verification:
- `command`: result
```

If the commit includes changes Codex did not author, state that they were included at the user's request rather than implying authorship.

## Safety Notes

- **Never assume the commit author is correct — verify it** (workflow step 2). Repo-local git config overrides have silently committed under the wrong account before; asserting the global config value is not a check. After the first push of a session, verify the platform author once: `gh api repos/<owner>/<repo>/commits/<sha> --jq .author.login` must return the declared account.
- Never pass `--author`, never add `Co-authored-by: Cursor <cursoragent@cursor.com>`, and never leave that trailer in a pushed commit if you can avoid it.
- Do not overwrite, revert, or discard local changes just to make the push easier.
- If push is rejected because the remote advanced, fetch and integrate the remote using the repository's existing preference when known. If unknown, prefer `git pull --rebase` for a linear branch unless the repository history suggests merge commits are standard.
- If conflicts occur, stop after preserving the conflict state and explain the conflicted files and next action needed.
