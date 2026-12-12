---
name: switch-github-account
description: Switch the active GitHub CLI account with `gh auth` when the user asks to switch, use, or authenticate as a GitHub account, or asks to perform GitHub work under a named account. Supports any number of accounts already configured in `gh`.
---

# Switch GitHub Account

Use the user's existing GitHub CLI authentication. Never request, display, copy, or store tokens or passwords. Switching the active `gh` account is local and reversible.

**GitHub access rule:** Once this skill is triggered, use the `gh` CLI for every GitHub operation in the requested flow, including repository/PR/issue reads, diffs, checks, comments, and review submission. Do not use the Codex GitHub integration, browser automation, or another GitHub client as a fallback. This keeps all reads and writes on the selected CLI identity. If `gh` is unavailable or cannot complete an operation, report the specific failure and stop GitHub work rather than silently changing tools or accounts.

## Workflow

1. Read the available accounts and active account using `gh auth status --hostname github.com`. Run it with a bounded timeout so an unavailable credential helper cannot stall the task.
2. Match the user's requested account against the listed logins, case-insensitively. Do not assume there will always be two accounts or hard-code account names.
3. If the user gives a unique login, switch directly without asking them to confirm:

   ```sh
   gh auth switch --hostname github.com --user <login>
   ```

   If the user says “switch accounts” without identifying the target and the configured accounts make the target ambiguous, ask which listed login they want. If only one non-active account is configured, switch to it.
4. Verify the switch with `gh auth status --hostname github.com` and `gh api user --jq .login`. Confirm the resulting login before doing the requested GitHub work. If the requested login is not configured, do not use the currently active account.
5. If verification fails, report the concrete CLI/network/authentication error. Do not claim the switch succeeded based only on selecting an account. Do not silently use a different account or fall back to another credential.
6. Continue with the user's requested GitHub task under the verified active account, using only `gh`. For a PR review, use `gh pr view`, `gh pr diff`, `gh pr checks`, and `gh api` as needed to inspect the full PR/check state; submit findings with `gh pr review` and inline comments with `gh api` only after the review is complete. Do not switch accounts back unless the user asks.

## Guidance

- Trigger for direct requests such as “switch to my other GitHub,” “use account X,” “authenticate as X,” or a GitHub task explicitly requested under a named account.
- A request for work “as X” authorizes selecting that configured account; it does not authorize using another account if X is unavailable.
- For enterprise hosts, inspect and switch the host the user specifies. If no host is specified, use `github.com`.
- `GH_TOKEN` or `GITHUB_TOKEN` environment variables override stored keyring credentials for `gh`. If authentication fails or resolves to the wrong identity while such a variable may be set, exclude the variable for the call (`env -u GH_TOKEN -u GITHUB_TOKEN gh ...`) and never print its value. Report the override fact to the user instead of silently working around it.
- Never expose credential values from `gh auth status`; report only account names, active state, and scopes when relevant.
