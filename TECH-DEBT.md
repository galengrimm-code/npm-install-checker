# Tech Debt

> Prioritized list of scaling, security, and quality issues.
> Updated by the CLAUDE.md session maintenance protocol.
> Items move up/down tiers as context changes. Delete when fixed.

---

## Ship-Blockers

_None_

## Should-Fix

_None_

## Quality-of-Life

- **missing-env-example (P4):** No .env.example — low priority since the project has no env vars, but good practice for future contributors
- **formatting-inconsistency (P4):** No .prettierrc found — add one and run `npx prettier --write .` to enforce consistent formatting
- **No tests (P4):** Core logic in npm-install-checker.js (parsePackageNames, checkTyposquat, levenshtein, checkPackage result structure) has no automated test coverage — consider adding tests with Node's built-in `node:test`
