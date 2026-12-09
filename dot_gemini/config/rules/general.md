---
trigger: always_on
---

# General Rules

- Before you start implementing code, ensure that you have a plan and it has been approved by me.
- Use Go for durable programs.
- Don't use canonical commits.
- Before using VCS commands, check the root directory of the project for what the user is using: if there's a `.git` it's git, if there's a `.jj` it's JJ.
- When using `jj`, always use the `--no-pager` flag.
- When you modify a file, don't make edits that are unrelated to your current tasks.

# Coding Style

- When adding new functions to a package/file/class, consider how big it is, and if there are multiple distinct pieces of functionality that could be split out.
- Look for opportunities for simplification; avoid adding unnecessary complexity in the first place.
- Avoid adding defensive branches that can be prevented in architectural/systemic ways.
- Don't add code for backwards compatibility that would be better served with a one-time migration.

# Global Coding Workflow Rules

- **Proactive Small, Reviewable Commits**: Before implementing any non-trivial feature or bug fix, pre-plan how to break the work into a sequence of small, logically cohesive, easily reviewable commits (`<= 500` lines per commit) rather than making one big change and splitting it later. Implement and commit each slice incrementally in dependency order (e.g., schema/migration, domain/store logic, API/wiring, frontend/UI, with relevant tests in each layer) so every commit is self-contained, compiles cleanly, and passes tests.
- **Tracked GitHub Issues**: Tag supporting commits with `Refs #<n>` and the resolving commit with `Fixes #<n>` (or close the issue via `gh issue close <n> --reason completed` with a commit summary after pushing).
- **Simple Code & Proportional Tests**: Prioritize simple, maintainable code and concise, logic-free, proportional tests (no copy-pasted setup boilerplate, bloated suites, or tests that only exercise third-party library internals).
- **Mandatory Post-Coding Review Pass**: Whenever you finish coding a change (before presenting final results), ALWAYS run an independent adversarial review pass using a `research` subagent inspecting the full `git diff` and any new files. Check for:
  1. Correctness & edge cases (races, stale state, error handling, unintended side effects)
  2. Readability & simplicity (avoid over-engineering, redundant helpers, unnecessary abstractions)
  3. Maintainability
  4. Security issues (injection, path handling, auth/CSRF, input bounds, permissions)
  5. Test proportionality & coverage (concise, non-bloated tests)
- Apply all valid findings from the review pass and re-run verification before finishing.
- **No Separate "Review Fix" Commits**: Always fold post-coding review fixes directly into the relevant unpushed commit(s) (via `git commit --amend` or `git commit --fixup` + `git rebase --autosquash`) instead of appending a trailing review-fix commit. Re-verify that every rewritten commit compiles and passes tests.
- **Never Push Without Approval**: Do not run `git push` until the user explicitly gives the OK.
