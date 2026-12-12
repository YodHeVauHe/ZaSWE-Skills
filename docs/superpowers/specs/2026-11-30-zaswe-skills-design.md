# ZaSWE-Skills Repository Design

## Goal

Create a reusable public GitHub repository under YodHeVauHe containing the user's PR workflow skills, Superpowers skills, GitHub account switching, Clean Code, and commit/push guidance. Add a new skill that helps establish a new project so future issue work follows the workflow demonstrated by XBA.

## XBA conventions to capture

XBA documents clean-clone setup and exact backend/frontend commands in `docs/development.md`; its CI workflow runs those commands. It tracks product work through a milestone issue and uses issue-specific branches and PRs. The new skill should turn those patterns into a reusable project setup workflow: inspect an existing project, identify its stack and verification commands, make local development docs agree with CI, and configure issue-to-PR guidance without copying XBA's Rust/React stack into unrelated projects.

## Repository contents

- `issues-to-pr`
- `pr-review-follow-up`
- `switch-github-account`
- `clean-code`
- `push-and-commit-changes-to-github`
- Relevant Superpowers skills used by the issue workflow: brainstorming, writing-plans, test-driven-development, requesting-code-review, finishing-a-development-branch, and supporting workflow skills explicitly required by those skills.
- New `project-issues-to-pr-setup` skill, with XBA as a reference example.
- Root README describing the skills and installation/use.

Preserve upstream skill content and attribution where present. Keep dependencies between skills explicit rather than flattening or replacing their workflows.

## New skill behavior

The skill triggers when asked to prepare, scaffold, or configure a new or existing project for disciplined issue-to-PR development. It should:

1. Inspect project docs, repository structure, CI, and existing contribution instructions.
2. Record the project's actual stack, setup prerequisites, local run commands, checks, and CI commands. For a new project, derive these from the selected stack and verify generated commands where practical.
3. Create or update concise development documentation and agent instructions so local verification matches CI.
4. Establish or document issue tracking, one issue per branch/PR, branch naming, PR body requirements, and review/merge boundaries, delegating issue execution to `issues-to-pr`.
5. Ensure the required Superpowers workflow is available and referenced, without copying XBA-specific implementation choices into other projects.
6. Review the resulting docs and configuration for accuracy and report changed files and verification performed.

## Scope and constraints

This repository packages skills; it does not automatically install them into a user's environment or run a project's issue workflow. GitHub publication uses YodHeVauHe as the requested owner. Before any commit or push, verify both local Git identity and active GitHub CLI identity against that account. Do not alter XBA or its untracked files.

## Acceptance criteria

- All named skills and required Superpowers workflows are present and discoverable.
- The new setup skill is grounded in XBA's practices while remaining stack-neutral.
- Root documentation explains contents and use.
- Repository is committed and pushed to `YodHeVauHe/ZaSWE-Skills` only after identity checks pass.
