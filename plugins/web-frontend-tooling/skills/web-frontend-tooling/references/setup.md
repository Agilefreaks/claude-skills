# Web Frontend Tooling — Setup

When asked to set up, configure, onboard, or create a rules file for this skill:

1. Read all existing project rules (`.claude/rules/`, `CLAUDE.md`) to understand what is already configured. Do not duplicate package-manager, build, or test commands — those are project-level concerns.
2. Inspect the project for existing tooling: `package.json` (scripts + devDependencies + `packageManager` field), lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lockb`), `.eslintrc*`, `.prettierrc*`, `.oxlintrc.json`, `.oxfmtrc.json`, `.husky/`, `.lintstagedrc*`, `tsconfig.json`, `knip.json`. Detect the package manager from the lockfile / `packageManager` field (see Step 0 in `SKILL.md`) and use it for every command — do not assume npm.
3. Present interactive choices for each skill-specific decision:
   - **Linter** — oxlint (preferred) or keep/adopt ESLint. Detect which is present.
   - **Formatter** — oxfmt (preferred) or keep/adopt Prettier. Detect which is present.
   - **Hook split** — pre-commit (format staged) + pre-push (type-check + lint) is the default. Offer to also lint staged files at commit time (heavier pre-commit).
   - **Dead-code detection** — include knip as an on-demand/CI script (recommended) or skip.
   - **Config reconciliation** — when the existing codebase deviates from the starting configs, choose per concern: change the config to match the code, or reformat/fix the code to match the config.
4. Write `.claude/rules/web-frontend-tooling.md` containing only the user's choices that deviate from the defaults in `SKILL.md`. If all defaults are accepted, confirm no rules file is needed and stop.

**What to defer to a human:** The reconcile-vs-reformat decision when an existing codebase deviates from the starting config — never silently impose a style on existing code. Always present both options and let the human pick per project.
