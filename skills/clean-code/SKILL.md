---
name: clean-code
description: Apply Clean Code-inspired maintainability discipline whenever Codex writes, modifies, generates, or substantially refactors code in any language, including production code, tests, scripts, migrations, configuration-as-code, APIs, UI components, and bug fixes. Use this skill for implementation tasks to prefer clear names, focused functions, simple control flow, explicit error handling, useful tests, small well-scoped changes that follow the existing codebase style, and a visible post-verification `graphify update .` run when graphify is available.
---

# Clean Code

## Overview

Use this skill as a practical coding checklist inspired by Robert C. Martin's *Clean Code*. Optimize for code that another maintainer can read, change, and test without reconstructing hidden intent.

Treat these as heuristics, not rituals. Existing project conventions, correctness, security, performance constraints, framework idioms, and the user's explicit requirements take precedence over arbitrary rule-following.

## Workflow

1. Read nearby code before editing. Match established naming, error handling, module boundaries, formatting, and test patterns.
2. State the smallest useful design in your own reasoning before changing files. Prefer direct code over premature abstractions.
3. Build a working theory of the changed area: what problem it solves, which data flows through it, which invariants must hold, and why the existing design is shaped this way.
4. Write or update focused tests when behavior changes, defects are fixed, or risk is non-trivial. If tests are impractical, record why and verify another way.
5. Implement in small coherent steps. Keep unrelated refactors, formatting churn, and opportunistic rewrites out of scope.
6. After code has been written or updated and the relevant tests or verification pass, update the codebase knowledge graph with `graphify update .` from the repository root when graphify is available. If graphify cannot run, report that limitation instead of silently skipping it.
7. Review the diff against the checklist below before claiming completion.

## Required Visibility

When this skill is used for code changes, the final response must include a short verification line with the exact test or check commands that ran and the graphify result. Use one of these forms:

- `Graphify: ran graphify update . after verification.`
- `Graphify: not run because <specific reason>.`

Do not bury this in vague wording such as "updated knowledge graph" without naming the command.

## Understanding Gate

Treat AI-generated code as a draft, not an answer. Do not keep code you cannot explain.

Before finalizing generated or heavily assisted code, be able to explain it in simple terms, as if teaching an attentive 8-year-old:

- What this code is for.
- What each important function, class, component, query, or route does.
- What goes in, what comes out, and what can go wrong.
- Why this code belongs in this file or module.
- Which existing convention, boundary, or product rule it follows.
- Which tests or checks prove the explanation is true.

If the explanation is fuzzy, stop and inspect the surrounding system before editing further. The target is green-zone understanding: enough clarity to reject, simplify, or redirect plausible-looking code that would damage the architecture over time.

## Coding Standards

### Names

- Use intention-revealing names for variables, functions, classes, files, tests, and flags.
- Prefer domain terms already used by the codebase.
- Avoid misleading, cute, overly generic, or abbreviation-heavy names unless they are established local idioms.
- Make boolean names read as predicates, such as `isEnabled`, `hasAccess`, or project-equivalent style.

### Functions

- Keep each function focused on one responsibility at one consistent level of abstraction.
- Prefer short functions when that improves readability, but do not fragment simple logic into needless indirection.
- Minimize parameters. Group related values into existing domain types when it clarifies the API.
- Avoid hidden side effects. Separate commands that mutate state from queries that return data when practical.
- Remove duplication by extracting shared meaning, not by forcing unrelated code through a confusing abstraction.

### Structure

- Keep modules, classes, and components small enough to explain with a single clear purpose.
- Put high-level orchestration where readers expect it; push detail into well-named helpers.
- Keep construction/configuration separated from runtime behavior when it improves testability or readability.
- Wrap third-party boundaries behind local helpers when direct usage would leak complexity across the codebase.
- Prefer simple control flow. Use guard clauses, early returns, and table-driven logic when they make intent clearer.

### Error Handling

- Handle errors explicitly and close to the boundary that can add useful context.
- Preserve original error information unless there is a strong reason to hide it.
- Avoid sentinel values, swallowed exceptions, and ambiguous `null`/`None` returns when clearer result types, exceptions, or validation paths exist locally.
- Keep error handling from obscuring the main path; extract helpers only when it improves the reader's flow.

### Comments

- Prefer code that explains itself through names and structure.
- Add comments for non-obvious intent, constraints, tradeoffs, external protocol quirks, or security/performance reasoning.
- Do not add comments that merely restate the code.
- Remove stale comments and commented-out code when touching the same area.

### Tests

- Keep tests readable, deterministic, and focused on behavior.
- Use descriptive test names that explain the scenario and expected outcome.
- Prefer one behavioral reason to fail per test, while following the project's existing test style.
- Cover edge cases, error paths, and regressions for the changed behavior.
- Keep test setup small. Use builders or fixtures only when they reduce noise without hiding important facts.

### Formatting

- Let project formatters, linters, and conventions decide formatting.
- Preserve vertical ordering that helps readers discover the code: public API before private detail unless local style differs.
- Avoid broad reformatting in files where the requested change is narrow.

## Refactoring Discipline

- First make the existing behavior observable with tests or a clear verification path.
- Make the smallest change that improves the design for the current task.
- Improve nearby code when it directly reduces risk or complexity for the requested change.
- Do not introduce patterns, layers, dependency injection, factories, base classes, or generic utilities without concrete pressure from the code.

## Final Self-Review

Before finalizing code changes, check:

- You can explain the changed code in plain language without hiding behind framework or AI-tool jargon.
- You understand the architectural reason the change belongs where it was made.
- Names reveal intent without requiring comments.
- Functions and modules have clear responsibilities.
- Main flow is easy to scan.
- Error cases are explicit and tested or otherwise verified.
- Duplicated knowledge has been removed when doing so clarified the code.
- Tests cover the behavior changed.
- `graphify update .` was run after successful verification when graphify was available, or the final response explains why it was not.
- No unrelated churn, dead code, debug output, or placeholder TODOs remain.
- The final response reports the verification actually run, the explicit graphify result line, and any remaining risk.
