---
name: project-issues-to-pr-setup
description: Prepare a new or existing software project for reliable issue-to-PR development. Inspect its stack, docs, CI and verification commands; establish contributor guidance and connect the project to the issues-to-pr and Superpowers workflows. Use when scaffolding a project or configuring an existing repository to handle work through reviewed pull requests.
---

# Project Issues-to-PR Setup

Make a project easy to clone, run, verify, and change one issue at a time. Fit the setup to the repository that exists; do not transplant another project's stack or commands.

## Choose the path

- **Existing project:** inspect its root, package/build manifests, contributor and agent instructions, CI workflows, test layout, recent issue/PR patterns, and current Git state before editing. Preserve user changes.
- **New project:** use the approved product and technical decisions. Scaffold only the requested foundation, then verify its documented setup and checks against the files actually generated.
- If the project purpose, platform, or stack is unknown and cannot be inferred from approved context, ask one focused question before choosing it. Do not invent product requirements.

## Establish the project contract

Record the following from evidence in the repository:

1. Supported runtime/tool versions and prerequisites.
2. Clean-clone installation and local run commands.
3. Formatting, lint, type, test, and build commands, including working directories and required environment.
4. CI workflows and their triggers.
5. Important architecture boundaries and where new behavior belongs.

Prefer the repository's existing sources of truth. Make local verification docs agree with CI; if they differ, determine whether the docs or workflow are stale, make the narrow correction, and explain it. Never claim a command works without running it when the environment permits. Mark unavailable checks and why.

## Add maintainable guidance

Create or update a concise development guide and agent instructions appropriate to the repository. Include actual setup/check commands, conventions confirmed from the codebase, and a short architecture map. Avoid duplicating long policy documents; link to one canonical location. Add CI only when requested or needed to meet the accepted project goal, and keep it limited to the documented checks.

For a new project, provide a minimal working vertical slice and a repeatable verification path before adding optional infrastructure. Do not add frameworks, services, dependencies, or elaborate templates without a concrete project requirement.

## Issue-to-PR operating model

Connect the project to the `issues-to-pr` skill and its required Superpowers workflows. The setup should state that each issue gets its own branch and PR, branches start from the default branch, branches are named after the issue (XBA uses `issue-N-short-slug`), and PR descriptions explain what changed, why, and how it was verified. Review occurs before opening the PR; `issues-to-pr` stops at the PR and leaves merging to the human. A merge happens only under an authorization the human has given. Returned review feedback follows `pr-review-follow-up`, which defines when a merge is authorized and does not by itself authorize edits. Do not create issues or start implementation unless the user asked for that work.

Use the installed workflow skills as written. Before relying on them, confirm the Superpowers skills are installed where the agent loads them; see [runtime detection](../issues-to-pr/references/runtime-detection.md). At minimum, preserve their brainstorming, planning, test-driven implementation, code review, and branch finishing gates. Do not summarize them into a shortcut or claim they ran during project setup.

## XBA reference: what to reuse

See [xba-example.md](references/xba-example.md). XBA's useful pattern is that `docs/development.md` describes clean-clone prerequisites and exact Rust and frontend commands, while `.github/workflows/ci.yml` runs the same checks. Its README points to the product requirements, development guide, and milestone issue. Reuse this alignment and traceability. Treat Rust, React, Node 22, Axum, and SQLite as XBA facts only, never default choices for a different project.

## Finish and report

Review the diff for scope, valid links, correct commands, secrets, and accidental edits. Run the checks relevant to changed configuration and documentation where practical. Report the created/updated files, verification commands and outcomes, any checks not run, and any decisions the user still needs to make. After code changes, follow the repository's graphify instructions when available.
