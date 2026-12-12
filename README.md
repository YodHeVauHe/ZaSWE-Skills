# ZaSWE Skills

A curated collection of agent skills for disciplined project setup, issue-to-PR delivery, GitHub identity, code quality, and frontend design.

## Included

### Issue-to-PR workflow

| Directory | Skill name | Purpose |
| --- | --- | --- |
| `skills/project-issues-to-pr-setup` | `project-issues-to-pr-setup` | Prepare a new or existing project for issue-based work. XBA is the worked example in `references/xba-example.md`; the guidance itself is stack-neutral. |
| `skills/issues-to-pr` | `issues-to-pr` | Turn a GitHub issue into a reviewed pull request. |
| `skills/pr-review-follow-up` | `pr-review-follow-up` | Handle review feedback that comes back on an open pull request. |
| `skills/switch-github-account` | `switch-github-account` | Select and verify the GitHub CLI account before GitHub work. |
| `skills/push-and-commit-changes-to-github` | `push-and-commit-changes-to-github` | Commit with a subject, Changes, and Verification message, then push. |

### Supporting workflows

| Directory | Skills | Purpose |
| --- | --- | --- |
| `skills/superpowers` | 15 skills, including `brainstorming`, `writing-plans`, `test-driven-development`, `systematic-debugging`, `requesting-code-review`, `finishing-a-development-branch` | Design, planning, review, and branch gates that `issues-to-pr` depends on. |
| `skills/clean-code` | `clean-code` | Readable, low-complexity implementation habits. |

### Design and site skills

| Directory | Skills | Purpose |
| --- | --- | --- |
| `skills/taste-skill` | `design-taste-frontend` | Art direction, reference images, and a browser check for frontend work. |
| `skills/impeccable` | `impeccable` | Design vocabulary: polish, critique, and audit commands. |
| `skills/juliobsz-skills` | `awwwards`, `jury` | Building and judging award-caliber websites. |
| `skills/site-clone` | `clone-site`, `dom-clone`, `remix-site`, `shader-extract` | Site teardown, rebuild, pixel-diff check, and re-skin. Install all four together; they reference each other. |

## Install

Copy a skill directory into the skill directory your agent reads, keeping its `references`, `scripts`, and `assets` alongside `SKILL.md`. Some skills only work with companion skills:

- `issues-to-pr` and `project-issues-to-pr-setup` expect the Superpowers workflows in `skills/superpowers`, plus `pr-review-follow-up`.
- `clone-site` calls `dom-clone` and `shader-extract`; copy the whole `skills/site-clone` directory.
- `impeccable` runs a command engine next to its launcher and downloads a version-pinned copy on first use, so it needs network access once.

Read each `SKILL.md` before applying it. Skills are Markdown instructions, not executable packages; nothing here installs itself.

## Sources and attribution

Each third-party skill keeps its upstream license file inside its directory. Local copies differ from upstream only where a comment or sentence used a section-reference symbol; those now spell out the word "section".

| Source | Directory | License | Upstream commit |
| --- | --- | --- | --- |
| https://github.com/YodHeVauHe/issues-to-pr | `skills/issues-to-pr` | MIT | Local working tree, including one `SKILL.md` edit not yet pushed upstream |
| https://github.com/obra/superpowers | `skills/superpowers` | MIT | `eafe962` |
| https://github.com/Leonxlnx/taste-skill | `skills/taste-skill` | MIT | `952435f` |
| https://github.com/pbakaus/impeccable | `skills/impeccable` (its `plugin/skills/impeccable` build, with `NOTICE.md`) | Apache-2.0 | `bc91dce` |
| https://github.com/juliobsz/skills | `skills/juliobsz-skills` (`awwwards`, `jury`) | MIT | `9532295` |
| https://github.com/cth9191/site-clone | `skills/site-clone` | MIT | `f01d396` |

`project-issues-to-pr-setup` uses XBA (https://github.com/NzeNdiWamanyi/xba) as a reference example only; no XBA files are copied. `pr-review-follow-up`, `switch-github-account`, `push-and-commit-changes-to-github`, and `clean-code` are copies of skills installed on the author's machine, kept as they were.
