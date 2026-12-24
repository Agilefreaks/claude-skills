# Code Review — Setup

When asked to set up, configure, onboard, or create a rules file for this skill:

1. Read all existing project rules (`.claude/rules/`, `CLAUDE.md`) to understand what is already configured. Do not duplicate conventions, commands, or checks that already exist in the project's configuration.
2. Inspect the project for issue/PR linking conventions, CI configuration, linter/formatter configs, and code review platform indicators.
3. Present the user with interactive choices for each skill-specific decision, using a choice dialog with options for each:
   - **Context Gathering** — how to locate the relevant issue or ticket for a PR (branch naming, PR body keywords, task management integration)
   - **Build Verification** — how to verify the build is passing (CI status checks, specific commands)
   - **Coding Conventions** — project-specific checks beyond the skill's defaults (architecture rules, style rules already enforced by linters)
   - **Output Format** — custom structure for the review output, or use the built-in format
   - **Review Detail** — how much prose each finding gets: *Brief* (default — a short lead, with collapsed details only when the lead cannot stand alone), or *Standard* (every finding carries a details block with the reasoning behind it, for teams who review asynchronously and want fewer round trips). This dials prose only; neither setting changes which findings are reported.
   - **Posting Mechanics** — how to post the review (GitHub PR comment, inline comments, stdout)
   - **Re-review Thread Handling** — on a re-review, what to do with your own prior finding threads: *Reply and resolve* (default — reply in-thread and resolve threads that are fixed or answered), *Reply only* (reply in-thread but leave resolution to humans), or *Summary only* (never touch prior threads; report their status only in the summary)
   - **CI Integration** — offer to generate a GitHub Actions workflow that runs this review automatically on every PR. Always ask this, even if no `.github/workflows/` directory exists yet — this may be the project's first workflow. Present model choices: *Opus (recommended)* / *Sonnet* / *Fable* / *Skip*. Default: Opus. When presenting Fable, say what the trade is: the strongest reviewer available, at a higher per-token cost (point them at the current pricing page), with safety classifiers that, like the other models', can decline a security-heavy diff — which surfaces as a failed CI run rather than a review. Pass model **aliases**, not dated identifiers, so the workflow tracks the current release instead of pinning a retired one.
4. Write `.claude/rules/code-review.md` containing only the user's choices. Omit any decision where the user accepts the default — the skill's built-in behavior handles those.
5. If the user opted in to CI Integration:
   a. Read `assets/code-review.yml` (in this skill's directory, beside `references/`) as the workflow template.
   b. Substitute `--model opus` with `--model <chosen-model>` if the user chose a different model.
   c. If `.github/workflows/code-review.yml` already exists in the project, show a diff and ask for confirmation before overwriting.
   d. Write the workflow to `.github/workflows/code-review.yml` (create `.github/workflows/` if it doesn't exist).
   e. Remind the user to add `CLAUDE_CODE_OAUTH_TOKEN` as a repository secret:
      - Generate the token locally with: `claude setup-token`
      - Add it at: **GitHub repo → Settings → Secrets and variables → Actions → New repository secret**

**What to defer to a human (CI Integration):** The user must add the `CLAUDE_CODE_OAUTH_TOKEN` secret and verify that branch protection rules allow the action to post review comments. Setup cannot check or configure those.

If the user accepts all defaults and no choices were made, confirm that no rules file is needed and stop.
