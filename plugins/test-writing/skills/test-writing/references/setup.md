# Test Writing — Setup

When asked to set up, configure, onboard, or create a rules file for this skill:

1. Read all existing project rules (`.claude/rules/`, `CLAUDE.md`) first. Do not
   duplicate test commands, framework choices, or conventions that already exist.
2. Inspect the project for testing indicators: test directories, test-framework
   dependencies in package manifests, CI test steps, coverage tooling, and the
   existing tests themselves (to read the prevailing style).
3. Present the user with interactive choices for each skill-specific decision:
   - **Test levels in use** — which pyramid levels the project maintains (unit,
     component, integration, system/E2E) and where each lives.
   - **Persistence vs. external services** — which datastores are owned (test for
     real) and which dependencies are vendor/third-party (mock at the
     wire/transport boundary).
   - **Coverage expectations** — what the project considers adequate per change type.
   - **Test style conventions** — naming, structure (AAA / Given-When-Then),
     one-concept-per-test policy.
   - **Test data strategy** — fixtures, factories, builders, and any sanctioned
     provisional setup pattern (see Phase 3 in `SKILL.md`).
4. Write `.claude/rules/test-writing.md` containing only the user's choices. Omit
   any decision where the user accepts the default — the skill's built-in behavior
   handles those.

If the user accepts all defaults, confirm that no rules file is needed and stop.
