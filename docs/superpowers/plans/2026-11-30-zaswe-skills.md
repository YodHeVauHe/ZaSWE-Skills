# ZaSWE-Skills Repository Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox syntax for tracking.

**Goal:** Build and publish a reusable skills repository under YodHeVauHe with the user's PR workflows and an XBA-informed project setup skill.

**Architecture:** Keep each skill in its own directory with its original name and supporting references. Add a root README and a new stack-neutral project setup skill grounded in XBA's development documentation, CI, and issue/PR practices.

**Tech Stack:** Markdown Agent Skills, Git, GitHub CLI.

**Spec:** `docs/superpowers/specs/2026-11-30-zaswe-skills-design.md`

## Global Constraints

- Publish as `YodHeVauHe/ZaSWE-Skills`.
- Preserve source skill workflows and supporting files; include attribution where available.
- Do not modify XBA or its untracked files.
- Verify Git identity and active GitHub CLI account before every commit and push.
- Commit messages must use subject, Changes bullets, and Verification bullets, without trailers.

## Review Focus

- Skill references to missing supporting files must be detected by a repository-wide link/path review.
- XBA-specific stack assumptions must not leak into stack-neutral setup guidance; review against a non-Rust/React example.
- GitHub identity mismatch must stop publication; verify both identities immediately before writes.
- Required Superpowers dependencies must be included or clearly documented; inventory cross-skill references.
- Project setup guidance must keep local verification commands aligned with CI; compare examples against XBA docs and workflow.

---

### Task 1: Assemble existing workflow skills

**Files:**
- Create: `skills/issues-to-pr/` from installed `issues-to-pr` skill and references
- Create: `skills/pr-review-follow-up/` from installed skill and references
- Create: `skills/switch-github-account/` from installed skill
- Create: `skills/clean-code/` from installed skill
- Create: `skills/push-and-commit-changes-to-github/` from installed skill
- Create: `skills/superpowers/` containing required Superpowers workflows and their referenced files
- Create: `skills/taste-skill/`, `skills/impeccable/`, `skills/juliobsz-skills/`, and `skills/site-clone/` from the user-provided repositories, preserving upstream directory names and references

- [x] Inspect the skill directories and licensing/attribution in `Leonxlnx/taste-skill`, `pbakaus/impeccable`, `juliobsz/skills`, and `cth9191/site-clone` with `gh`.
- [x] Copy their relevant design and site cloning skills, preserving references and frontmatter.
- [x] Copy complete original workflow skill directories, preserving references and frontmatter.
- [x] Inventory links in copied skills and ensure referenced files are present.
- [x] Review copied content for prohibited section-sign characters and replace occurrences with the word section if any occur.

### Task 2: Write the XBA-informed setup skill

**Files:**
- Create: `skills/project-issues-to-pr-setup/SKILL.md`
- Create: `skills/project-issues-to-pr-setup/references/xba-example.md`

- [x] Document triggers for setting up a new or existing project for issue-to-PR development.
- [x] Require inspection of project structure, contribution guidance, CI, and exact local setup/check commands.
- [x] Require development documentation to agree with CI and distinguish stack-specific findings from reusable workflow.
- [x] Define issue tracking, one issue per branch/PR, PR content, review boundaries, and delegation to `issues-to-pr`.
- [x] Use XBA's `docs/development.md`, `.github/workflows/ci.yml`, README, and issue-specific history as the concrete example; do not prescribe its Rust/React choices to other projects.
- [x] Keep skill under 500 lines and verify referenced files exist.

### Task 3: Add repository documentation

**Files:**
- Create: `README.md`
- Modify: `docs/superpowers/specs/2026-11-30-zaswe-skills-design.md`
- Modify: `docs/superpowers/plans/2026-11-30-zaswe-skills.md`

- [x] Explain repository purpose, list skills, and describe how to install/use them.
- [x] Document upstream attribution and skill dependencies.
- [x] Review all markdown links and code paths.

### Task 4: Validate and publish

**Files:**
- Repository-wide review; no new files expected.

- [x] Check YAML frontmatter, skill names/descriptions, line limits, and internal references.
- [x] Search repository output for the prohibited section-sign character; ensure none appear.
- [x] Review complete Git diff and status.
- [x] Verify effective `git config user.name` and `git config user.email`, repo-local `user.*`, and `gh api user --jq .login` all match YodHeVauHe before commit and again before push.
- [ ] Create the GitHub repository under YodHeVauHe, commit using the required message structure, and push.
- [ ] Verify the pushed commit author through GitHub API and report repository URL, commit, and checks.
