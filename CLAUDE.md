# Claude Code — AgileFreaks Skills Repo

## What this repo is

A plugin marketplace for Claude Code and Claude.ai Cowork. It contains skills distilled from real AgileFreaks project experience, packaged as installable plugins.

**No build system. No test runner. No package dependencies.** All content is Markdown and JSON. The one gate that can fail a PR is `.github/workflows/validate.yml`, which validates the manifests and every `SKILL.md` frontmatter and checks that plugin versions agree across the three places they are written. `code-review.yml` also runs on every PR, but it reports rather than blocks.

## Plugin structure

```
plugins/<name>/
  .claude-plugin/plugin.json   # plugin manifest
  skills/<name>/SKILL.md       # skill content
  README.md                    # plugin documentation
```

The marketplace manifest lives at `.claude-plugin/marketplace.json`.

## Adding a plugin

1. Create `plugins/<name>/` with the three files above
2. Add an entry to `.claude-plugin/marketplace.json`
3. Add a row to the Plugin Catalogue table in `README.md`
4. Add an entry under `[Unreleased]` in `CHANGELOG.md`
5. Run `claude plugin validate plugins/<name>` and `claude plugin validate .` — CI runs both, plus a version-agreement check

See `.claude/rules/marketplace.md` for field requirements and conventions.

## Writing SKILL.md files

Skills must be generic and reusable across any project. No project-specific names, paths, tools, or commands belong in a skill file. Project-specific configuration lives in companion rules files in the consuming project.

See `.claude/rules/skill-authoring.md` for the full authoring rules.

## Versioning

- Plugin versions are semver, written in three places that must agree: `plugin.json`, the plugin's entry in `marketplace.json`, and its row in the README Plugin Catalogue. CI fails the PR when they drift
- `CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) — new entries under `[Unreleased]`, promoted to a dated version on release
- On release, cut a GitHub Release (tag + notes) to trigger Slack notification — see `.claude/rules/marketplace.md` ("Publishing a release")

## Guiding principles

Before contributing, read `.claude/soul.md`. It captures why this repo exists and the principles that should inform every change.

## Plugin setup

Each skill can include **Setup** instructions in its `references/setup.md`, named from a short Setup section in SKILL.md, that guide interactive configuration when a user says "set up [skill]". The setup reads the consuming project's existing rules, inspects for relevant config files, presents interactive choices, and generates a `.claude/rules/<skill-name>.md` companion rules file. No external metadata files are needed — the setup instructions travel with the skill, and are loaded only when setup is asked for.

See `.claude/rules/skill-authoring.md` for how to write a Setup section.

## Rules files

Detailed rules are in `.claude/rules/`:
- `skill-authoring.md` — how to write SKILL.md files, including setup sections
- `marketplace.md` — how to maintain marketplace structure and versioning
