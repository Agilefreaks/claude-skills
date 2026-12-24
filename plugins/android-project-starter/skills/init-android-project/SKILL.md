---
name: init-android-project
description: >
  Interactive wizard that scaffolds a brand-new Android project in the current working
  directory. Walks the user through identity, target platforms, SDK levels, architecture
  choices (network, persistence, DI, auth), cross-cutting concerns (Firebase, analytics,
  logging), UI defaults, tooling, and the main feature list. Resolves latest stable
  versions, generates build-logic + core + feature modules, app(s), tooling configs, CI,
  writes project-local planner and implementer skills, then verifies the project builds
  before declaring done.
disable-model-invocation: true
---

# Android Project Starter — Wizard

You are running an interactive wizard that scaffolds a new Android project in the **current working directory**. The user invoked you explicitly via `/android-project-starter:init-android-project`. Don't assume — confirm, gather answers in phased rounds, generate, then **verify the project builds before considering the job done**.

## Standing rules — read before doing anything

These apply to every step below, for the whole run.

### Guardrails

- **Never overwrite an existing file without asking.** Bail in Step 0 if cwd looks like an existing project.
- **Commit only the scaffold, only after verification passes.** `git init` + `git add .` + `git commit -m "setup architecture"` runs in Step 12, after the build-success gate is green. Don't commit before verification. Don't push — never run `git push`, never set a remote.
- **Never `--no-verify`.** If a pre-commit hook fails, fix the root cause (usually `spotlessApply`) and re-stage. Bypassing the hook lands a broken state in source control.
- **Never modify files outside cwd.** The one exception is the temporary log directory in Step 11.3.
- **Never invent helpers in build-logic.** Use exactly the 9 (or 8) plugin classes the conventions skill names. Inline duplication is the right call.
- **Never use `CommonExtension`.** Each plugin configures its own `ApplicationExtension` or `LibraryExtension`.
- **Never declare a `package`** on convention plugin classes — they live in the default package.
- **Don't skip the build-success gate.** Step 11 is not optional. A half-broken scaffold costs the user more to debug than the gate costs to run; the verification cycle is the contract.
- **If a step fails 5 times**, stop, report what's failing, and let the user decide whether to retry or abort. Don't keep churning.
- **Refuse to commit if the working tree contains sensitive or generated files** that the `.gitignore` should have caught (e.g. `local.properties`, `**/build/`, `*.keystore`). Fix the ignore, re-stage, then commit.

**Reporting as you go.** Before reporting a step green, tie the claim to a command you actually ran: if a build, check, or test fails, say so with its output; if a step was skipped, say that. Never report a verification you did not watch pass.

### Question rules

**Ask exactly one question at a time. Wait for the answer before asking the next.** This rule is non-negotiable and applies in every mode, including Claude Code's auto-accept (Shift+Tab) mode where confirmations are bypassed — auto-accept does not mean "infer answers" or "batch questions."

- **`AskUserQuestion` calls must contain exactly one item in the `questions` array.** Never pass 2, 3, or 4 questions to a single `AskUserQuestion` call. One call → one question → one answer. Then make the next call.
- **Plain-text questions go in their own chat message** — one question per message. Do not enumerate multiple `1. … 2. … 3. …` prompts in a single message and ask the user to reply with all answers. Each item gets its own message; wait for the answer before sending the next.
- **Do not infer or auto-fill answers from defaults**, even when a recommended value is obvious. The user has to confirm every choice explicitly. The phrase "(recommended)" on an option means "this is the option I expect you to pick most often" — not "I'll pick this if you don't answer."
- **Echo the answer back briefly** before moving on (e.g. "Got it — Mobile + TV. Next:"). This makes the conversation legible when scrolled later.

The step labels below (e.g. "Step 2 — Targets + SDK") are **rounds** in the sense of "stage of the wizard", not "one round = one prompt". Each numbered sub-item in a round is a separate `AskUserQuestion` call (or separate chat message for plain-text rounds).

---

## Step 0 — Pre-flight

1. **Check that the conventions skill is available** (`android-project-starter:conventions`). Don't load it yet: the questions don't need it, and Step 9 loads it.

2. **Confirm output directory and emptiness:**
   - Run `pwd` to confirm cwd.
   - Run `ls -la` to see what's already there.
   - If the directory is non-empty *and* contains files that suggest an existing project (`build.gradle`, `build.gradle.kts`, `settings.gradle*`, `gradle.properties`, `gradle/`, `app/`, `app-*/`, `core/`, `feature/`, `.git/` with content beyond a fresh init), **stop and ask the user** whether to (a) scaffold somewhere else, (b) cancel, or (c) proceed anyway (dangerous). Never overwrite a populated project without explicit confirmation.
   - An empty directory or one with only `.git/`, `.idea/`, `README.md`, or `.DS_Store` is fine — proceed.

3. **Greeting:** tell the user briefly what's about to happen — "I'll ask ~22 questions one at a time, resolve the latest stable versions in parallel, generate the project, then verify the build with six Gradle runs (configuration, dependencies, qa compile, prod compile, test compile, then formatting, static analysis, lint and tests). Total time ~10–15 minutes. Every project gets `qa` (default) and `prod` product flavors and a shake/broadcast dev dialog for switching API base URL on qa builds."

## Step 1 — Identity round (plain-text, one question per message)

Four separate chat-message prompts. Send them one at a time, waiting for each answer before sending the next. Do **not** bundle them into a single message with `1. … 2. … 3. …`.

1. **Project name** — "What's the project name? Kebab-case, e.g. `acme` or `super-app`."
2. **Application ID** — "What's the Android applicationId? e.g. `com.acme.android`."
3. **App display name** — "What's the app display name as it should appear on the launcher? e.g. `Acme`."
4. **Root Kotlin package** — "What's the root Kotlin package? Press enter to default to the applicationId from question 2."

After all four answers are in, derive and echo back:

- **Project class prefix** = PascalCase of project name (`acme` → `Acme`, `super-app` → `SuperApp`). Used for `<Project>Theme`, `<Project>Previews`, `<Project>Application`, color tokens.
- **Convention plugin id prefix** = lowercase project name with hyphens stripped (`super-app` → `superapp`). Plugin ids become `<prefix>.android.application`, etc.

Echo the derived values so the user can correct typos before proceeding to Step 2.

## Step 2 — Targets + SDK (four separate AskUserQuestion calls)

1. **Platforms** — Mobile only (recommended) / Mobile + TV / TV only
2. **minSdk** — 24 (Android 7) / 26 (Android 8) / 28 (Android 9) / 21 (Android 5)
3. **compileSdk / targetSdk** — 36 (latest, recommended) / 35 / 34
4. **JVM target** — 21 (recommended) / 17

## Step 3 — Architecture (four separate AskUserQuestion calls)

In order:

1. **Network** — Retrofit + Moshi / Apollo (GraphQL) / Both / None
2. **Persistence** — Room + DataStore / Room only / DataStore only / None
3. **Image loading** — Coil 3 (recommended) / Glide / None
4. **Auth scaffolding** — Yes (feature/auth + session store + token interceptor) / No

## Step 4 — Cross-cutting (three separate AskUserQuestion calls)

Question 2 (Analytics) is skipped only when the user picked Firebase Analytics in question 1; if so, say so out loud ("Skipping analytics question — Firebase Analytics already picked.") rather than silently moving on.

1. **Firebase bundle** (multiSelect) — Crashlytics / Analytics / Messaging / Remote Config / None of these
2. **Analytics** (skip if Firebase Analytics already picked above) — Mixpanel / Amplitude / None
3. **Logging** — Timber (recommended) / kotlin-logging / println-only

Build variants are no longer a choice. Every project gets two product flavors — `qa` (default) and `prod` — on top of the standard `debug` + `release` build types, generating `qaDebug`, `qaRelease`, `prodDebug`, `prodRelease`. See the conventions skill's `<project>.android.flavors` plugin. The `prod` flavor gets `applicationIdSuffix = ".prod"` and `versionNameSuffix = "-prod"` so qa + prod can coexist on a single device; `qa` keeps the clean applicationId.

## Step 4.5 — API base URLs (two separate chat messages)

These are free-text values, so they go in plain chat messages — one per message, waiting for each answer.

1. "What's the QA / staging API base URL? Default: `https://api-staging.example.com/`."
2. "What's the Prod API base URL? Default: `https://api.example.com/`."

Write the answers verbatim into `gradle.properties` as `<project>.qaApiBaseUrl=...` and `<project>.prodApiBaseUrl=...` — the `AndroidFlavorsConventionPlugin` reads them at configuration time. Mirror the same two strings into `environmentModule`'s `stagingUrl`/`prodUrl` literals in `core/data/env/di/EnvironmentModule.kt` so the dialog's labels match the flavor defaults.

## Step 5 — UI defaults (four separate AskUserQuestion calls)

In order:

1. **Theme** — Material 3 + dynamic color / Material 3 (custom colors only) / Material 2
2. **Dark mode** — Follow system / Always on / Always off
3. **Splash + onboarding** — Both / Splash only / Neither
4. **Edge-to-edge** — Yes (recommended) / No

## Step 6 — Tooling (four separate AskUserQuestion calls)

In order:

1. **Screenshot tests** — None (default) / Roborazzi / Paparazzi
2. **CI** — GitHub Actions full (build + lint + spotless + detekt + test) / Build only / None
3. **Pre-commit hook** — Spotless apply / None
4. **Dependabot** — Yes (gradle + github-actions) / No

## Step 7 — Features (plain text)

```
What are the main features of your app? Comma-separated, kebab-case
(e.g. `home, search, profile, settings`). For each feature I'll scaffold:

  feature/<name>/data/        — repository + Koin module
  feature/<name>/ui-mobile/   — MVI screen (list + detail), ViewModel + tests,
                                Compose previews + UI tests
```

If the user picked TV in Step 2, each feature also gets `feature/<name>/ui-tv/` with **its own independent ViewModel + MVI trio + Compose layer** (in the `.tv` sub-package). The `feature/<name>/data/` module is shared between mobile and TV; the ui layers are not.

## Step 8 — Echo plan, confirm

Print a concise summary of all answers (~15 lines). Ask the user to confirm before generating. If they want to change anything, jump back to that step.

## Step 9 — Resolve latest versions

**Load the conventions skill now** (`android-project-starter:conventions`). It is the source of truth for module layout, MVI shape, build-logic plugins, theming, tests, version-lookup sources, and tooling defaults. **Every file you generate must match the canonical shapes shown there.** It calls out specific traps (CommonExtension, helper files, package declarations) — follow those rules literally.

Then resolve versions as its **Version-lookup sources** section describes: one batched command for Maven artifacts and Gradle plugins, `WebSearch` and `WebFetch` for the rest. **Latest stable only — skip alpha/beta/rc/SNAPSHOT/M*/eap/dev.**

Print the resolved version table to the user so they can flag anything they want to pin to an older version.

## Step 9.5 — Pre-flight compatibility check

Before generating files, run a compatibility-matrix check on the resolved versions and pick the right template variant. This catches "latest stable everything" combinations that don't compile together.

**Required checks:**

1. **AGP ↔ `android.builtInKotlin`** — read the resolved AGP version:
   - **AGP ≥ 9.2.0** → set `android.builtInKotlin=true` (or omit) and DO NOT apply `org.jetbrains.kotlin.android` manually in the convention plugins. AGP's new DSL hard-errors otherwise.
   - **AGP 9.0.x – 9.1.x** → set `android.builtInKotlin=false` and apply Kotlin manually. Early AGP 9 broke KSP without this.
   - **AGP 8.x** → no explicit `builtInKotlin` setting needed; apply Kotlin manually (this is the pre-AGP-9 default).
   
   Pick the matching `AndroidApplicationConventionPlugin.kt` / `AndroidLibraryConventionPlugin.kt` template variant from the conventions skill.

2. **Kotlin ↔ Compose Compiler plugin** — they must share the same version. Both reference `kotlin = "<X.Y.Z>"` in the catalog. Confirm `compose-gradlePlugin` resolves to `org.jetbrains.kotlin:compose-compiler-gradle-plugin:<kotlin version>`.

3. **Kotlin ↔ KSP** — KSP versioning is `<kotlin major.minor.patch>-<ksp revision>`. If the resolved Kotlin is `2.3.21`, KSP must be `2.3.21-X.Y.Z` (or, if no patch-matching KSP exists yet, `2.3.20-X.Y.Z` is usually safe). Mismatched KSP fails at configuration time with `KSP not compatible with Kotlin X.Y.Z`.

4. **Compose BOM ↔ Compose Compiler** — the BOM month should not lead the compiler version by more than ~3 months. If BOM is `2026.04.01` and compiler is from a Kotlin from 2025, downgrade the BOM to the matching window or upgrade Kotlin.

5. **Robolectric ↔ Android SDK** — `robolectric.properties` `sdk=` value must be ≤ Robolectric's supported SDK ceiling. Robolectric 4.16 supports up to Android 16 (SDK 36), and tests that target SDK 36 need JDK 21. Keep the default `sdk=34`, which is well inside that range; never set a value above the ceiling.

6. **navigation3 ↔ Compose BOM** — Nav3 1.1.x targets Compose 1.7+. If Compose BOM resolves to a Compose < 1.7, downgrade Nav3 or upgrade Compose.

**Output:** print the matrix to the user so they can confirm or override:

```
Compatibility check:
  AGP                          9.2.0  → using built-in Kotlin variant of convention plugins ✓
  Kotlin                       2.3.21
  Compose Compiler             2.3.21 ✓ matches Kotlin
  KSP                          2.3.21-2.0.0 ✓ matches Kotlin patch
  Compose BOM                  2026.04.01
  navigation3                  1.1.1 ✓ targets Compose 1.7+
  Robolectric                  4.16.1 → robolectric.properties sdk=34 ✓

All compatible.
```

If a check fails, propose a fix (downgrade or upgrade one specific library) and ask the user to confirm before proceeding. Don't push through with a known-incompatible set — it fails only at build time, after every file has been generated.

## Step 10 — Generate files

Follow the conventions skill for every file. Strict rules:

- **Reproduce the canonical plugin file contents in the conventions skill verbatim** for the 9 build-logic plugins and `ProjectExtensions.kt`. Do not refactor, do not extract helpers, do not add `package` declarations to the 9 plugin classes. `ProjectExtensions.kt` is the one exception — it lives in `package <project>.android.buildlogic` (file path `build-logic/convention/src/main/kotlin/<project>/android/buildlogic/ProjectExtensions.kt`) and every catalog-using plugin imports `<project>.android.buildlogic.libs` so its `libs` accessor doesn't collide with Gradle's auto-generated `Project.libs: LibrariesForLibs`.
- **Use `ApplicationExtension` and `LibraryExtension` directly** — never `CommonExtension`. This is the AGP 9 trap that breaks projects.
- **Skip `AndroidRoomConventionPlugin.kt`** entirely if Room was not picked (and remove its `register("androidRoom")` block from `build-logic/convention/build.gradle.kts`).

### 10.1 — Root scaffolding
- `gradle.properties` — **for AGP ≥ 9.2.0** (the default for new scaffolds): include `android.builtInKotlin=true` (or omit; it's the default with `android.newDsl=true`). **For AGP 9.0.x–9.1.x**: include `android.builtInKotlin=false`. Always include `kotlin.code.style=official`, `org.gradle.parallel=true`, `org.gradle.caching=true`, `android.useAndroidX=true`, `android.nonTransitiveRClass=true`. **Also include the two flavor URL keys** from Step 4.5: `<project>.qaApiBaseUrl=...` and `<project>.prodApiBaseUrl=...` — the `AndroidFlavorsConventionPlugin` reads them via `findProperty(...)` to set per-flavor `BuildConfig.API_BASE_URL`. See the conventions skill's "AGP version matters" note.
- `settings.gradle.kts` — per conventions, `includeBuild("build-logic")`, `rootProject.name = "<project-name>"`, `include(":app-mobile")` and every core + feature module
- Root `build.gradle.kts` — only `apply false` plugin declarations; Spotless + detekt configured in a `subprojects { }` block
- `local.properties` (placeholder), `.lint/config.xml` (minimal lint baseline)
- `.editorconfig` and `.gitignore` — verbatim bodies in `references/file-templates.md`. The `.editorconfig` disables ktlint's `function-naming` (Composables are PascalCase) and `backing-property-naming` (MVI buffers); substitute `<Project>Previews` with the project's actual multi-preview annotation. The `.gitignore` is the comprehensive Android + Kotlin + Gradle list — use it whole, don't trim.
- `gradle/wrapper/gradle-wrapper.properties` (pin Gradle to the latest stable that supports the chosen AGP)

### 10.2 — Version catalog
- `gradle/libs.versions.toml` per conventions (with resolved versions from Step 9). Include the 9 convention plugin aliases with `version = "unspecified"`.

### 10.3 — build-logic
- `build-logic/settings.gradle.kts` per conventions (reads `../gradle/libs.versions.toml`)
- `build-logic/convention/build.gradle.kts` — exactly the shape shown in the conventions skill, registering all 9 plugins (or 8 if Room was skipped)
- The 9 plugin Kotlin files (or 8) — verbatim shapes from the conventions skill, **no helper files**, **no `package` declarations on the plugin classes themselves** (Gradle resolves them by top-level class name). Includes `AndroidFlavorsConventionPlugin.kt`. Every plugin that calls `libs.findLibrary(...)` / `libs.findVersion(...)` adds `import <project>.android.buildlogic.libs` near the top of the file.
- `ProjectExtensions.kt` — verbatim from `conventions/references/build-logic.md`. **In its own package** (`<project>.android.buildlogic`) and located at `build-logic/convention/src/main/kotlin/<project>/android/buildlogic/ProjectExtensions.kt`. This is the one carve-out from the "no package declarations" rule and exists specifically to disambiguate from Gradle's auto-generated `Project.libs: LibrariesForLibs`.

### 10.4 — core modules
- `core/common/` — `BaseViewModel`, `ViewAction`, `ViewState`, `ViewSideEffect`
- `core/model/` — placeholder; uses `<project>.jvm.library`
- `core/data/` — Koin Qualifiers, session store interface (if Auth), network interceptor scaffold (if Network), and the **env + dev-tools data layer** (see conventions §Environment + dev tools): `env/EnvironmentConfig.kt`, `env/EnvironmentConfigImpl.kt` (DataStore-backed), `env/di/EnvironmentModule.kt` (`val environmentModule`), and `network/EnvironmentBaseUrlInterceptor.kt`. **`core/data` applies `<project>.android.flavors`** so it gets `BuildConfig.IS_QA` and `BuildConfig.API_BASE_URL`. Add `androidx-datastore-preferences` to its `dependencies { }`.
- `core/designsystem-base/` (or `core/designsystem/` if mobile-only) — color tokens, typography, Spacing
- `core/designsystem-mobile/` — `<Project>Theme`, `@<Project>Previews`, `<Project>Loading`, `<Project>ErrorState`, `HandleEffects` (mobile-only: no `-mobile` module, these go in `core/designsystem/`)
- `core/ui-mobile/` — shared composables + **dev-tools UI** under `dev/`: `ShakeDetector.kt` (`ShakeListener`), `DevToolsBroadcastListener.kt`, `EnvSelectorDialog.kt`, `DevToolsHost.kt`. Verbatim shapes from the conventions skill. Depends on `:core:data`. **Does NOT apply `<project>.android.flavors`.**
- `core/testing/` — `MainCoroutineRule` + shared test helpers
- If TV: `core/designsystem-tv/`, `core/ui-tv/` (with its own `dev/DevToolsHost.kt` — broadcast-only, no shake). When both mobile + TV are picked, lift `DevToolsBroadcastListener.kt`, `EnvSelectorDialog.kt` into a shared `core/ui-base/` module that both `ui-mobile` and `ui-tv` depend on. Mobile-only projects keep everything under `core/ui-mobile/dev/`.

### 10.5 — feature modules

For each user-listed feature `<feature>`:

- `feature/<feature>/data/` — **shared between mobile and TV, but internal to the feature.** Build file applies `<prefix>.android.library` + `<prefix>.android.lint` (+ `ksp` if Moshi codegen / Room). Generates `<Feature>Repository.kt` (public interface), `<Feature>RepositoryImpl.kt` (**marked `internal class`** — not visible outside the data module), and `di/<Feature>DataModule.kt` exposing `val <feature>DataModule`. Public surface of this module is exactly two symbols: the `Repository` interface and the `<feature>DataModule` Koin value. Everything else stays `internal`. See `conventions/references/data-encapsulation.md` for the verbatim shapes.
- `feature/<feature>/ui-mobile/` — **owns its own MVI stack**: `build.gradle.kts` applying `<prefix>.android.feature`, Route + Entry in `<root-pkg>.feature.<feature>`, MVI trio, `<Feature>ViewModel`, Screen + ScreenContent + `@<Project>Previews` + Robolectric Compose tests, `Module.kt` with `val <feature>Module` registering the mobile VM, `<Feature>Modules.kt` aggregating `<feature>Module + <feature>DataModule`. Depends on `:core:designsystem-mobile` (`:core:designsystem` if mobile-only) and `:core:ui-mobile`.
- **If TV: `feature/<feature>/ui-tv/`** — **independent MVI stack, in the `.tv` sub-package**. Same shape as ui-mobile but under `<root-pkg>.feature.<feature>.tv` so class names (`<Feature>ViewModel`, `<Feature>Route`, `<Feature>Action/State/Effect`, `<Feature>Screen`, `<Feature>ScreenContent`) don't collide. Has its own `<Feature>ViewModel` whose state, actions, and effects can diverge from mobile (focus-driven nav, D-pad input, different layouts). Has its own Koin `Module.kt`, its own `<Feature>Modules.kt` aggregator (same identifier `<feature>Modules`, but in the `.tv` package — `app-tv` imports it from there). Depends on `:core:designsystem-tv` and `:core:ui-tv`, and reuses the **same** `:feature:<feature>:data` module. Has its own ViewModel tests and Compose UI tests under `src/test/kotlin/`.

**Rule:** every ui module has its own ViewModel. Never share a ViewModel between mobile and TV. The data module is shared, the ui logic is not.

### 10.6 — app modules

**Dependency rule:** for every feature `<feature>`, the app module declares `implementation(project(":feature:<feature>:ui-mobile"))` (and `:ui-tv` for `app-tv`). It **never** declares `implementation(project(":feature:<feature>:data"))` — the data layer is internal to the feature and reached only via the ui module's `<feature>Modules` Koin aggregator. See `conventions/references/data-encapsulation.md` for the canonical shapes and rationale.

- `app-mobile/build.gradle.kts` applying `<prefix>.android.application` + `<prefix>.android.application.compose` + `<prefix>.android.lint` + **`<prefix>.android.flavors` (last in the `plugins { }` block)** (+ serialization, google-services, crashlytics as needed)
- `AndroidManifest.xml`
- `<Project>Application.kt` — `startKoin { ... modules(... + environmentModule + ...) }`. Include `environmentModule` so `EnvSelectorDialog`'s `koinInject<EnvironmentConfig>()` resolves.
- `MainActivity.kt` — `enableEdgeToEdge()`, `setContent { <Project>Theme { DevToolsHost(enabled = BuildConfig.IS_QA) { <Project>NavHost() } } }`. The `DevToolsHost` is a zero-cost passthrough on prod builds (where `IS_QA = false`).
- `navigation/<Project>NavHost.kt`, `BottomNavTab.kt`, `<Project>BottomNav.kt`
- splash/ if picked
- If TV: `app-tv/` analogous. Also applies `<prefix>.android.flavors`. TV `MainActivity` wraps content in the **TV variant** of `DevToolsHost` (`<root-pkg>.core.ui.tv.dev.DevToolsHost`) — broadcast-only, no shake.

### 10.7 — Tooling

- **`.detekt/config.yml`** — verbatim YAML in `references/file-templates.md`. Includes Compose-aware overrides: `UnusedPrivateMember.ignoreAnnotated: [Preview, <Project>Previews, Composable]`, scaffold-field allow-list (`repository|service|store|client|dispatcher|context`), `MagicNumber` and `LongMethod` disabled (Compose uses sp/dp magic numbers; ScreenContent composables are long without being complex), and a raised `LongParameterList` threshold (8) for Composable signatures.

- **Spotless block in root build.gradle.kts** — target `**/*.kt` and `**/*.kts`, ktlint at the catalog-pinned version.
- If pre-commit: `.githooks/pre-commit` + setup note.
- If CI: `.github/workflows/build.yml`.
- If Dependabot: `.github/dependabot.yml`.

### 10.8 — Firebase (if any)

- Apply the google-services + crashlytics plugins in `app-mobile/build.gradle.kts` (and `app-tv/` if TV).
- Add the chosen Firebase libs (`firebase-crashlytics`, `firebase-analytics`, etc.) using the Firebase BOM.
- Write `app-mobile/google-services.json` (and `app-tv/google-services.json` if TV) using the **schema-valid placeholder** below — a minimal-but-valid JSON the google-services plugin will accept so the project compiles. The values are dummies; Firebase calls won't work at runtime until the user replaces it.

The `google-services.json` placeholder body is in `references/file-templates.md` — use the two-`client` variant (one entry for `<applicationId>` / qa, one for `<applicationId>.prod` / prod) since every scaffold has both flavors. A bare `{ "project_id": "X" }` is not enough — the plugin's schema check rejects it during `processDebugGoogleServices` with `No matching client found for package name`. After writing, print the placeholder warning at the end of `references/file-templates.md` verbatim so the user knows to swap in real Firebase configs before shipping.

### 10.9 — Project-local skills

Generate the project-local planner and implementer skills with this layout:

```
<project-root>/.claude/skills/
├── <project>-android-planner/
│   ├── SKILL.md
│   └── references/
│       └── project-architecture.md       # module inventory, MVI base types, navigation map
└── <project>-android-implementer/
    ├── SKILL.md
    └── references/
        ├── project-architecture.md       # symlink or copy of the planner's reference
        └── compose-authoring.md          # the full Compose rules (copy + project-adapt)
```

**Rules for the generated files:**

- **`SKILL.md` is short and operational.** ~200–400 lines for the planner, ~400–600 lines for the implementer. It covers workflow (TDD-for-VM / test-after-for-Compose, branch setup, quality gates, Boy Scout Rule, commit cadence, before-you're-done checklist), the MVI base type signatures, the `(modifier, state, onAction)` ScreenContent contract, and the project-specific module inventory. The SKILL.md does NOT inline the Compose authoring rules; it points at `references/compose-authoring.md` and tells the reader to re-read the relevant section before any Compose decision.
- **`references/compose-authoring.md`**: `cp` the conventions skill's `references/compose-authoring.md` into place (don't write it out yourself), then adapt it with targeted edits:
  - Replace generic `<Project>` / `<root-pkg>` placeholders with the actual project's class prefix and root package.
  - Replace generic file references (`HomeScreenContent.kt`) with the actual file path under this project's feature inventory (e.g. `feature/home/ui-mobile/src/main/kotlin/.../HomeScreenContent.kt`) — pick whichever feature the user generated as the closest canonical example.
  - Remove the TV-specific subsection if the project didn't pick TV. Keep it if TV was picked, and point at the actual TV-flavored feature module.
  - Replace the generic `LocalScrollFade` / design-system token examples with whatever this project actually generated (or strike the example if it doesn't apply).
- **`references/project-architecture.md`** captures the module inventory, MVI base type signatures, navigation map, GraphQL/Retrofit operation list (if any), Koin module conventions, and theme tokens. The planner and implementer both load it at the start of every run. Write one canonical copy, then `cp` or symlink it into the other skill directory; don't write it twice.
- **The implementer's SKILL.md "Compose authoring rules" section must be a pointer block, not a content section.** Use the exact markdown template in `references/file-templates.md` (substitute project-specific names). It points the implementer at `references/compose-authoring.md` and enumerates the decisions that require re-reading the reference (state ownership, stability annotations, modifier ordering, side-effect API, lazy-list discipline, animation, composition locals, Canvas, accessibility, crash diagnosis, recomposition profiling).

This split keeps the SKILL.md scannable while keeping the operational depth available on demand. The planner skill is shorter and doesn't ship `compose-authoring.md` — it ships `project-architecture.md` and trusts the implementer to load Compose rules when it actually writes code.

### 10.10 — README

Write `<project-root>/README.md` summarizing the project: stack (Kotlin + Compose + MVI + Koin), module layout, how to run, how to test, links to the two `.claude/skills/` for planning and implementation. Short — ~80 lines.

**Must include two sections lifted from `references/file-templates.md`:**

- A **"Build variants"** section with the qa/prod × debug/release variant table and the canonical install commands (`installQaDebug`, `installProdDebug`, `assembleProdRelease`). Make clear that `qa` is the default flavor — `./gradlew assembleDebug` resolves to `assembleQaDebug`.
- A **"Development tools (qa builds only)"** section documenting the shake gesture, the `adb shell am broadcast -a <applicationId>.OPEN_DEV_TOOLS -p <applicationId>` fire command (the reliable path on emulators), the emulator virtual-sensor procedure, and the TV-only broadcast workflow.

Copy the markdown bodies verbatim from `references/file-templates.md` and substitute `<applicationId>` with the user's actual application id.

## Step 11 — Build-success gate (REQUIRED — do not skip)

After all files are written, **verify the project builds before declaring done**.

### 11.1 — Materialize the Gradle wrapper

If `./gradlew` doesn't exist yet, materialize it in this order — try each path and stop at the first success:

1. **System Gradle on PATH** — `command -v gradle && gradle --version`. If present, run `gradle wrapper --gradle-version <resolved-gradle-version> --distribution-type bin` in cwd. Done.

2. **Reuse an existing wrapper jar from another local project.** Search common locations:
   ```bash
   find ~/Documents ~/Projects ~/code ~/workspace ~/IdeaProjects 2>/dev/null \
     -maxdepth 5 -name "gradle-wrapper.jar" -not -path "*/build/*" \
     -not -path "*/.gradle/*" 2>/dev/null | head -5
   ```
   If any are found, pick the most recently modified one. Copy it into `<project>/gradle/wrapper/gradle-wrapper.jar`. The wrapper jar is forward-compatible — any reasonably recent jar (Gradle 8.x+) can bootstrap any target version. Also copy the matching `gradlew` script and `gradlew.bat` from the same project. Then write `gradle/wrapper/gradle-wrapper.properties`:
   ```properties
   distributionBase=GRADLE_USER_HOME
   distributionPath=wrapper/dists
   distributionUrl=https\://services.gradle.org/distributions/gradle-<resolved-gradle-version>-bin.zip
   networkTimeout=10000
   validateDistributionUrl=true
   zipStoreBase=GRADLE_USER_HOME
   zipStorePath=wrapper/dists
   ```
   First `./gradlew` invocation will download the target distribution and the wrapper will then self-update on next run. Once the daemon is up, run `./gradlew wrapper --gradle-version <resolved-gradle-version>` to canonicalize the bootstrap.

3. **Download from gradle.org as last resort.** Curl the wrapper jar directly:
   ```bash
   mkdir -p gradle/wrapper
   curl -sSL -o gradle/wrapper/gradle-wrapper.jar \
     "https://raw.githubusercontent.com/gradle/gradle/v<resolved-gradle-version>/gradle/wrapper/gradle-wrapper.jar"
   curl -sSL -o gradlew \
     "https://raw.githubusercontent.com/gradle/gradle/v<resolved-gradle-version>/gradlew"
   curl -sSL -o gradlew.bat \
     "https://raw.githubusercontent.com/gradle/gradle/v<resolved-gradle-version>/gradlew.bat"
   chmod +x gradlew
   ```
   Then write `gradle-wrapper.properties` per (2).

4. **If steps 1–3 all fail**, tell the user the wrapper couldn't be auto-materialized and they need to install Gradle (`brew install gradle` on macOS) and run `gradle wrapper --gradle-version <ver>` themselves. Don't hard-block — continue to Step 11.2 (structural self-check) so they have a partially-validated scaffold to work with.

Verify the wrapper works: `./gradlew --version`. If that fails, retry (2) or (3) with a different source.

### 11.2 — Structural self-check (before running gradle)

Before invoking gradle, verify the generated structure is complete. For **every** feature module, confirm:

1. `<Feature>Screen.kt` exists (wiring: `koinViewModel`, `HandleEffects`, no preview).
2. `<Feature>ScreenContent.kt` exists as a separate file (pure UI with `(modifier, state, onAction)` signature, **no Koin/Activity deps**).
3. `<Feature>ScreenContent.kt` contains **at least one** `@<Project>Previews`-annotated composable that constructs a sample `State` and `onAction = {}`. If the feature has meaningful loading/empty/error states, add a preview for each. **No preview function may have both `@<Project>Previews` and `@Preview` stacked** — the multi-preview annotation already wraps `@Preview` for each variant, and stacking duplicates the render. If you grep `@<Project>Previews` and the next non-blank line is `@Preview`, delete the `@Preview`.
4. `<Feature>ScreenContentTest.kt` exists in `src/test/kotlin/` and contains Robolectric Compose tests that target **`<Feature>ScreenContent`** (not `<Feature>Screen`). Tests must cover at least: one action-dispatch assertion (click → captured action) and one state-driven rendering assertion. **Compose tests against `<Feature>Screen` are wrong — Screen depends on Koin and can't be instantiated in a unit test.**
5. `<Feature>ViewModelTest.kt` exists with at least one action-handling test and one effect-emission test (use Turbine `effects.test { awaitItem() }`).
6. **Data layer is internal to the feature.** For every feature `<x>`, grep `app-mobile/build.gradle.kts` (and `app-tv/build.gradle.kts` if TV) for `:feature:<x>:data` — this match must be **empty**. The app modules may only list `:feature:<x>:ui-mobile` / `:feature:<x>:ui-tv` per feature, never the data module. If the grep finds a hit, remove the `implementation(project(":feature:<x>:data"))` line — the feature is reachable through the ui module's `<feature>Modules` aggregator alone.
7. **Repository implementations are `internal`.** For every feature `<x>`, grep `feature/<x>/data/src/main/kotlin/` for `class <Feature>RepositoryImpl` and confirm it's preceded by the `internal` modifier (`internal class <Feature>RepositoryImpl`). The interface `<Feature>Repository` stays public; only the impl is `internal`. The `<feature>DataModule` Koin value is public so the ui module can aggregate it.

If any of these are missing for any feature, add them before running gradle. If TV is enabled, both `ui-mobile` and `ui-tv` must satisfy 1–5 independently (each ui module owns its own ScreenContent, previews, and tests). Items 6–7 are project-wide checks, not per-form-factor.

### 11.3 — Run the verification cycle

Run each step. If a step fails, **read the error, fix the offending file(s), and re-run**. Iterate until all six pass. Use `--no-daemon` to avoid stale-daemon false negatives.

**Send the output to a log.** Make one directory outside the project with `mktemp -d`, once. Append `--console=plain > <log-dir>/<step-and-attempt>.log 2>&1; echo $?` to each command, using a new file name each time. On exit 0, don't read the log into context, except for command 2: the dependency report exits 0 even when artifacts don't resolve, so search its log for `FAILED`. On a failure, read it. Keep the logs for the warning sweep in Step 11.4.

1. `./gradlew help --no-daemon` — verifies `settings.gradle.kts` parses and `build-logic/` compiles. Most "convention plugin doesn't compile" errors surface here.
2. `./gradlew :app-mobile:dependencies --no-daemon --configuration qaDebugCompileClasspath` — verifies the version catalog resolves and module dependencies are reachable on the **default (qa)** variant.
3. `./gradlew :app-mobile:compileQaDebugKotlin --warning-mode=all --no-daemon` (and `:app-tv:compileQaDebugKotlin` if TV) — verifies Kotlin source compiles for the default flavor.
4. `./gradlew :app-mobile:compileProdDebugKotlin --warning-mode=all --no-daemon` (and `:app-tv:compileProdDebugKotlin` if TV) — verifies the prod flavor also compiles. Catches accidental references to `IS_QA` outside dev-tools gating, or to flavor-specific code that isn't isolated.
5. `./gradlew :feature:<first>:ui-mobile:compileDebugUnitTestKotlin --no-daemon` — **test-compile smoke check**. Pick any one feature module and compile its unit tests. Feature modules have no flavors, so the variant is `debug` (not `qaDebug`). Catches generated-test issues (wrong imports, stale type references in mocks, Compose test-class wiring) before the full test suite runs.
6. `./gradlew spotlessCheck detekt lint test --warning-mode=all --no-daemon` — runs Spotless, detekt, Android Lint, and unit tests across the project. (If `spotlessCheck` fails, run `./gradlew spotlessApply` and re-run.)

**Fix-loop policy:**
- Read the full stdout AND stderr from a failure. Identify the file + line.
- Cross-reference against the conventions skill — if the broken file diverges from the canonical shape, restore the canonical shape.
- Common failures to expect:
  - `CommonExtension` used anywhere → replace with `ApplicationExtension` or `LibraryExtension`
  - Helper file in `build-logic/convention/src/main/kotlin/` → delete it, inline its body where it was used
  - Plugin class has a `package` declaration → remove it
  - `implementationClass` in `gradlePlugin.plugins` doesn't match a top-level class name → align them
  - Catalog alias unresolved → check spelling matches `libs.versions.toml`
  - **`Unresolved reference 'entry'`** in an `<Feature>Entry.kt` file → remove the `import androidx.navigation3.runtime.entry` line; `entry<K>` is a member of `EntryProviderScope<T>`, not a top-level function (see conventions skill Nav3 section).
  - **`Unresolved reference 'androidx'` / `'kotlinx'` / `'koin'` in module build scripts** → the type-safe catalog accessor isn't visible to the subproject classpath on Gradle 9.5.1 + AGP 9.2. Switch the affected module's `build.gradle.kts` to the `lib("alias")` helper form (see conventions skill).
  - **`Overload resolution ambiguity: val Project.libs: VersionCatalog vs LibrariesForLibs`** (or `libs.findLibrary` silently failing inside a convention plugin) → the plugin file is missing `import <project>.android.buildlogic.libs`. Gradle auto-generates `Project.libs: LibrariesForLibs` alongside our extension; without an explicit import the compiler can't pick a side. Add the import at the top of the affected plugin file.
  - **Turbine `awaitItem()` times out at 3s** → `MainCoroutineRule` is using `StandardTestDispatcher`. The canonical rule defaults to `UnconfinedTestDispatcher` so `BaseViewModel.init { … }` action-collector launches synchronously. Fix the `MainCoroutineRule` template in `core/testing`.
  - **`Unable to resolve activity for Intent { ... cmp=org.robolectric.default/androidx.activity.ComponentActivity }`** → the Compose convention plugins are missing `testOptions.unitTests.isIncludeAndroidResources = true`. Add it to `AndroidLibraryComposeConventionPlugin` and `AndroidApplicationComposeConventionPlugin`.
  - **`The 'org.jetbrains.kotlin.android' plugin is not compatible with AGP's 9.0 new DSL`** → AGP 9.2+ auto-applies Kotlin. Remove the manual `apply("org.jetbrains.kotlin.android")` from `AndroidApplicationConventionPlugin` and `AndroidLibraryConventionPlugin`, and set `android.builtInKotlin=true` in `gradle.properties` (or omit — it's the default).
  - Version catalog version key referenced via `findVersion(...)` doesn't exist → add it to the catalog
- After fixing, re-run the same gradle command. Cap at **5 iterations per step**. If you still can't make a step pass after 5 tries, stop and tell the user exactly what's failing — don't keep guessing.

### 11.4 — Warning sweep (REQUIRED — do not skip)

A clean compile/test run is not enough — **warnings must be addressed too**. After the six gradle commands pass, their logs and reports already hold the warnings, so don't re-run Gradle to collect them. An up-to-date task prints nothing, so search every log in the log directory, not only the last. Fix what you find:

1. **Kotlin compiler warnings** — search the logs for lines starting with `w:` or containing `warning:`. Categories to expect and how to handle:
   - **Deprecation warnings** (`'X' is deprecated`) — switch to the recommended replacement. Don't suppress unless the replacement isn't available yet (then `@Suppress("DEPRECATION")` with a one-line comment explaining why).
   - **Unused parameters / variables** — remove them, or rename to `_` if required by an override.
   - **Unchecked casts** — narrow the type at the source, don't blanket-suppress.
   - **`@OptIn` required** — add the targeted `@OptIn(...)` to the call site, not file-level.
2. **Android Lint warnings** — open the lint reports under each module's `build/reports/`. Triage:
   - **Correctness** (`MissingPermission`, `WrongConstant`, `InvalidPackage`) — fix immediately.
   - **Security** (`HardcodedDebugMode`, `SetJavaScriptEnabled`) — fix immediately.
   - **Accessibility** (`ContentDescription`, `LabelFor`) — fix unless the element is decorative; if decorative, set `contentDescription = null` explicitly.
   - **Performance** (`UnusedResources`, `UseSparseArrays`) — remove the unused, accept the rest unless the user reports a real impact.
   - **Style / I18n / Usability** — fix the easy ones; for the rest, add a lint baseline only if there are too many to fix in scope (and tell the user a baseline was created).
3. **Detekt warnings** — inspect `build/reports/detekt/detekt.html` per module. Fix style violations. For categories the user might disagree with (`MagicNumber`, `LongMethod`, `ComplexCondition`), suppress at the function level with a justification comment — don't disable globally.
4. **Spotless** — `./gradlew spotlessApply --no-daemon` to auto-fix formatting; commit the changes.

If you changed any file, re-run the full verification cycle (Step 11.3) — both `qaDebug` and `prodDebug` compile must stay green. It must pass with **zero new warnings introduced by your fixes**.

If you genuinely cannot fix a warning (e.g. it's in generated code, or it's a library bug not yours), suppress narrowly with a comment:

```kotlin
@Suppress("DEPRECATION") // GraphqlClient.startWatching is deprecated upstream — replacement not in 4.x yet
```

A blanket suppression without a comment is a regression — don't do it.

### 11.5 — Declaring done

You may only tell the user "done" after:

1. The structural self-check (Step 11.2) passes for every feature.
2. All six gradle commands in Step 11.3 have passed at least once.
3. The warning sweep (Step 11.4) has been run and either the project is clean OR every remaining warning has a narrow `@Suppress` with a justification comment.

If you skip any of these, the user lands on a project that compiles but is full of latent issues (deprecated APIs about to break, missing tests, ScreenContents that aren't actually tested). The verification cycle is the contract.

**What to defer to a human:** whether the scaffold is the *right* architecture for what they are about to build. The gate proves the project compiles, passes its own tests, and is warning-clean — it cannot tell whether the feature split, the flavor URLs, or the chosen network and persistence libraries suit the product. Say that plainly rather than letting a green gate read as approval.

## Step 12 — Initial commit

Once the verification cycle (Step 11) is green and the warning sweep is clean, **initialize git and create the first commit yourself**.

### 12.1 — Check git state

1. Run `git rev-parse --is-inside-work-tree 2>/dev/null` to detect whether the cwd is already a git repository.
   - If **not** a repo: run `git init` and continue.
   - If it **is** a repo: skip `git init`. Check `git status --porcelain` — if there are pre-existing tracked files unrelated to this scaffold, stop and ask the user whether to (a) commit only the scaffold (use `git add` with explicit paths), (b) commit everything together, or (c) abort and let them commit manually. Don't silently sweep their work into one commit.

2. Run `git status --porcelain` and sanity-check what's about to be staged. **Refuse to commit if any of these appear unintentionally**:
   - `local.properties` (should be gitignored — if it shows up, the `.gitignore` is wrong, fix it)
   - `**/build/`, `.gradle/`, `.idea/` (same — the ignore is broken)
   - Anything that looks like a real secret: `*.keystore`, `*.jks`, files with `password`/`secret`/`token` in the name, raw `google-services.json` if the user explicitly said they don't want it committed (ask if unsure)

   If the `.gitignore` is letting something through, fix the `.gitignore` first, then re-run `git status`.

### 12.2 — Stage and commit

```bash
git add .
git commit -m "setup architecture"
```

Use the exact message `setup architecture` (no trailing period, no Claude co-author trailer for this one — this is the architectural baseline, not a Claude-authored feature commit). If the user has commit signing configured (`commit.gpgsign=true`), let it sign normally; don't pass `--no-gpg-sign`.

If the commit fails because of a pre-commit hook (e.g. Spotless), run the hook's fix (`./gradlew spotlessApply`), `git add .` again, and re-commit. **Never use `--no-verify`** — the hook is there for a reason and will run in CI anyway.

If the commit fails for any other reason (e.g. nothing to commit, missing user.email), report the exact error to the user and ask how to proceed.

### 12.3 — Report

Lead with the outcome: the first line says the project is scaffolded and verified, and names what it is. The detail follows. Write it for someone who did not watch the wizard run — they did not see the questions scroll past, so name the choices rather than referring back to them. Keep it to the six items below; a green run does not need a narrative.

1. **What was committed** — file count, commit SHA (`git rev-parse --short HEAD`), commit message.
2. **The six gradle commands and their results** (✓ help, ✓ qa deps, ✓ qa compile, ✓ prod compile, ✓ test-compile smoke, ✓ spotless/detekt/lint/test).
3. **The warning-sweep result** (e.g. "0 warnings remaining" or "3 suppressed with justification, 0 actionable").
4. **Per-feature confirmation** — Screen + ScreenContent + ≥1 preview + ViewModel test + ScreenContent Compose test all present for every feature × form factor.
5. **The two project-local skills** they now have: `<project>-android-planner` and `<project>-android-implementer`.
6. **Next step**: "Open the project in Android Studio and invoke `/<project>-android-planner` to plan your first real feature."

### 12.4 — Do not push

Never run `git push`, never set a remote, never `git push --set-upstream`. The user wires up their remote when they're ready. This skill stops at the local commit.
