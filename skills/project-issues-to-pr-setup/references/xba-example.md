# XBA setup example

Source repository: https://github.com/NzeNdiWamanyi/xba

Reviewed project evidence:

- `docs/development.md` lists Rust and Node prerequisites, backend and frontend commands, environment variables, persistence conventions, and repository layout.
- `.github/workflows/ci.yml` runs three jobs: Rust formatting, release build, Clippy, and tests; frontend install, tests, typecheck, and build; and Deno checks and tests in `supabase/functions`.
- `README.md` links product requirements, development commands, and the milestone tracking issue.
- Recent history uses issue-specific work and commit subjects that reference issue 5.

Reusable lesson: a clean clone should have one clear place to learn setup and verification, and CI should execute those same checks. Keep a visible link between product requirements and tracked milestones. Adapt the tools and commands to each project's actual stack.
