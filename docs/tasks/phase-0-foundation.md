# Phase 0 — Foundation

**Goal:** an empty but complete monorepo where every rule from the ADRs is
enforced by tooling before the first feature is written.

**Exit criteria:** `pnpm build && pnpm test` passes on CI; lint blocks
forbidden imports; license check blocks non-allowed dependencies.

| ID | Title | Type | Size | Depends on | Status |
|----|-------|------|------|------------|--------|
| P0-01 | Initialize repository and workspace | infra | S | — | done |
| P0-02 | Turborepo task pipeline | infra | S | P0-01 | done |
| P0-03 | Shared TypeScript and build presets | infra | S | P0-01 | done |
| P0-04 | Scaffold all packages | infra | M | P0-03 | done |
| P0-05 | Lint, format and environment-boundary rules | infra | M | P0-03, P0-04 | done |
| P0-06 | Vitest setup | infra | S | P0-03 | done |
| P0-07 | Changesets with fixed versioning | infra | S | P0-04 | done |
| P0-08 | Dependency license check | infra | S | P0-01 | done |
| P0-09 | CI workflow | infra | M | P0-02, P0-05, P0-06, P0-08 | done |
| P0-10 | Playground app | infra | S | P0-04 | done |
| P0-11 | CONTRIBUTING and PR template | docs | S | — | done |
| P0-12 | Reserve npm scope and check trademark | infra | S | — | done |
| P0-13 | ADR: error model and shared isomorphic code | adr | S | — | done |

---

### P0-01 · Initialize repository and workspace
- **Type:** infra · **Package:** root · **Size:** S
- **Depends on:** —
- **Refs:** [ADR 0002](../decisions/0002-monorepo-tooling.md)
- **Done when:**
  - [x] Git repository initialized, `.gitignore`, `.gitattributes`, commit convention and `commit-msg` hook.
  - [x] `.editorconfig`.
  - [x] Root `prepare` script runs `git config core.hooksPath .githooks`.
  - [x] `.nvmrc` / `engines` pin Node.js LTS; `packageManager` pins pnpm.
  - [x] `pnpm-workspace.yaml` includes `packages/*`, `apps/*`, `examples/*`, `tests/*`.

### P0-02 · Turborepo task pipeline
- **Type:** infra · **Package:** root · **Size:** S
- **Depends on:** P0-01
- **Refs:** [ADR 0002](../decisions/0002-monorepo-tooling.md)
- **Done when:**
  - [x] `turbo.json` defines `build`, `typecheck`, `lint`, `test`, `dev` with correct `dependsOn` and outputs.
  - [x] Root scripts `pnpm build|test|lint|typecheck` run through Turbo with caching.
  - Verified with two throwaway packages (not committed): topological order (`^build` built the dependency before its consumer), content-based cache (full re-run → `FULL TURBO`, ~5.4s → 34ms), and cache invalidation on a source edit (`inputs`). `dev` is `cache: false, persistent: true` and has no real task to run yet (added in P0-10/P0-04).

### P0-03 · Shared TypeScript and build presets
- **Type:** infra · **Package:** `tooling/` · **Size:** S
- **Depends on:** P0-01
- **Refs:** [04 — conventions](../04-packages.md#naming-and-code-conventions)
- **Done when:**
  - [x] Base `tsconfig` with `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`.
  - [x] Separate presets for browser (DOM lib) and Node (no DOM lib) packages.
  - [x] Shared `tsup` preset producing ESM + type declarations.
  - Verified with a throwaway package built against each preset (not committed): `noUncheckedIndexedAccess` catches an unguarded index, the Node preset has no DOM lib, the browser preset compiles JSX against a `react` peer, and `tsup` + `@scenith-render/tsup-config` emit ESM and a `.d.ts`. Pinned `typescript` to `5.9.3` because `tsup`'s declaration bundler is not yet compatible with `typescript@7` (see [tooling/README.md](../../tooling/README.md)).

### P0-04 · Scaffold all packages
- **Type:** infra · **Package:** all · **Size:** M
- **Depends on:** P0-03
- **Refs:** [04 — layout](../04-packages.md#repository-layout), [ADR 0007](../decisions/0007-mit-license.md)
- **Done when:**
  - [x] `core`, `schema`, `media`, `captions`, `transitions`, `player`, `bundler`, `renderer`, `cli` exist with `src/index.(ts|tsx)`, README, `"license": "MIT"`.
  - [x] `@scenith-render/schema` exposes two entries: root (`tsconfig.json`, no DOM lib) and `/react` (`tsconfig.react.json`, DOM + JSX); both type-check and build (`tsconfig.build.json` for bundling only).
  - [x] `react` is a peer dependency of browser packages (`core`, `media`, `captions`, `transitions`, `player`) and an optional peer of `schema` (only its `/react` entry needs it).
  - [x] Every package builds, type-checks and exports one placeholder with a passing test (`pnpm build|typecheck|test` all green across all 9 packages). Browser placeholders return a typed `ReactElement`, proving DOM + JSX; Node placeholders call `node:os`, proving the Node lib; `schema`'s root placeholder is a plain constant, proving no DOM/Node leak into the isomorphic entry.
  - Pinned `typescript@5.9.3` (not `7.x`, see [tooling/README.md](../../tooling/README.md)) also fixed `tsup`'s dts build for all packages. Fixed `scenithPreset`'s default entry glob (`src/index.{ts,tsx}`) to match `.tsx` placeholder sources — it previously only matched `.ts`.

### P0-05 · Lint, format and environment-boundary rules
- **Type:** infra · **Package:** `tooling/` · **Size:** M
- **Depends on:** P0-03, P0-04
- **Refs:** [04 — environment boundaries](../04-packages.md#environment-boundaries)
- **Done when:**
  - [x] ESLint + Prettier configured for all packages. `tooling/eslint`
    (`@scenith-render/eslint-config`) exports `scenithConfig({ package, environment,
    allowedInternalDeps, tsconfigRootDir, files?, project? })`; every package
    (the 9 product packages + the `tooling/*` packages themselves) has its
    own tiny `eslint.config.js` calling it, plus `eslint` and
    `@scenith-render/eslint-config` as direct devDependencies (pnpm doesn't hoist
    binaries, same reason as `tsup` in P0-03/04) and a `"lint": "eslint ."`
    script. Prettier is configured once at the root (`.prettierrc.json`,
    `format` / `format:check` scripts) since it needs no per-package
    parameterization.
  - [x] Lint fails if a browser package imports Node built-ins or a Node
    package — `no-restricted-imports` over `node:module`'s `builtinModules`
    (both bare and `node:`-prefixed forms), for every environment except
    `"node"`.
  - [x] Lint fails if `@scenith-render/schema` root entry imports React or DOM APIs —
    the `"isomorphic"` environment forbids `react`/`react-dom`/`react/jsx-runtime`
    imports and browser globals (`window`, `document`, ...) via
    `no-restricted-globals`; `@scenith-render/schema`'s `eslint.config.js` calls
    `scenithConfig` twice (once per entry, each with its own `files` +
    `project`), since its two entries need different rules in the same package.
  - [x] Lint fails if the dependency graph from
    [04](../04-packages.md#dependency-graph) is violated — `scenithConfig`
    computes `all @scenith-render/* packages − self − allowedInternalDeps` and feeds
    it to `no-restricted-imports`, so every package only has to state what it
    *is* allowed to import.
  - [x] Each rule has a failing fixture test —
    `tooling/eslint/index.test.js` runs `scenithConfig`'s output through
    ESLint's `Linter` class against real package tsconfigs (no mocking): one
    test per rule, plus one proving an *allowed* import is not flagged.
    `pnpm --filter @scenith-render/eslint-config test` → 5/5 passing.
  - Verified end-to-end: `pnpm build && pnpm typecheck && pnpm lint && pnpm test`
    all green (12 packages lint, 10 packages test, including
    `@scenith-render/eslint-config` itself).
  - Two real bugs found and fixed while wiring this up: (1) `eslint-plugin-react`
    does not support ESLint 10 yet (peer range caps at `^9.7`) — dropped it,
    kept only `eslint-plugin-react-hooks` (which does support 10) for
    `rules-of-hooks`/`exhaustive-deps`. (2) Prettier's markdown printer treats
    a leading `+`/`-` after a bullet as a *nested* list marker and rewrites
    `- + pro` to `- - pro`, corrupting every ADR's pros/cons list — `*.md` is
    now excluded in `.prettierignore` until that convention changes.

### P0-06 · Vitest setup
- **Type:** infra · **Package:** root · **Size:** S
- **Depends on:** P0-03
- **Done when:**
  - [x] Vitest workspace config; `jsdom` environment for browser packages,
    `node` for Node packages. The environment split was already in place per
    package since P0-04 (each package's own `vitest.config.(js|ts)`); what
    this task adds is the root [`vitest.config.ts`](../../vitest.config.ts),
    which aggregates every package (`test.projects: ["packages/*",
    "tooling/eslint"]`) into one process. `tooling/typescript` and
    `tooling/tsup` have no tests and are left out.
  - [x] Coverage report generated in CI — `@vitest/coverage-v8` (v8
    provider), `pnpm test:coverage` (`vitest run --coverage`, text + html +
    lcov). This is a **separate** script from `pnpm test` (which still goes
    through Turborepo, per-package, cached, uninstrumented) because Vitest's
    coverage/reporting options are workspace-level — they only take effect
    from the config that owns `projects` — and coverage instrumentation has
    a real cost that shouldn't slow down the everyday `pnpm test` loop. CI
    wiring (uploading the report) is P0-09.
  - Verified: `pnpm test:coverage` → 11 test files, 15 tests, 100% coverage
    (31/31 statements) — expected, since all source is still placeholders.
  - One real issue found: under `--coverage`, three of
    `@scenith-render/eslint-config`'s fixture tests (P0-05) — the ones that spin up a
    real TypeScript program via `projectService`/`project` — exceeded
    Vitest's default 5 s timeout (coverage instrumentation slows anything
    touching the TypeScript compiler). Fixed with a package-level
    `testTimeout: 20_000` in `tooling/eslint/vitest.config.js`; the tests
    themselves were correct, just slow under instrumentation.

### P0-07 · Changesets with fixed versioning
- **Type:** infra · **Package:** root · **Size:** S
- **Depends on:** P0-04
- **Refs:** [ADR 0002](../decisions/0002-monorepo-tooling.md)
- **Done when:**
  - [x] Changesets configured with all `@scenith-render/*` packages in one `fixed`
    group — [.changeset/config.json](../../.changeset/config.json) lists the
    9 product packages explicitly (not a `@scenith-render/*` glob, which would also
    match the private `tooling/*` packages); those 3 are listed in `ignore`
    instead, since Changesets would otherwise try to version them too.
  - [x] `pnpm changeset` documented in CONTRIBUTING — new "Versioning
    (Changesets)" section in [CONTRIBUTING.md](../../CONTRIBUTING.md).
  - Verified with a throwaway changeset (not committed): `pnpm changeset
    version` bumped all 9 product packages from `0.0.0` to `0.0.1` together
    and generated a `CHANGELOG.md` for each, while the 3 `tooling/*`
    packages stayed untouched. Then reverted (`git checkout` the
    `package.json`s, removed the generated changelogs) — this task adds no
    version bumps, just the configuration.
  - `pnpm changeset:version` / `pnpm changeset publish` are wired for later:
    the actual release run is built in [P6-07](phase-6-release.md).

### P0-08 · Dependency license check
- **Type:** infra · **Package:** root · **Size:** S
- **Depends on:** P0-01
- **Refs:** [ADR 0007](../decisions/0007-mit-license.md), [11](../11-legal-and-clean-room.md)
- **Done when:**
  - [x] Script fails when any production dependency has a license outside
    MIT, ISC, BSD-2/3, Apache-2.0, 0BSD —
    [scripts/check-licenses.mjs](../../scripts/check-licenses.mjs) (`pnpm
    check-licenses`) runs `pnpm licenses list --prod --json` (no extra
    dependency needed) and checks every reported license. Scope is
    production dependencies only, workspace-wide (including `tooling/*`'s
    own real dependencies, e.g. `@scenith-render/eslint-config`'s) — devDependencies
    never ship in a published `@scenith-render/*` package, so they're out of scope.
  - [x] Exceptions require an entry in an allowlist file with a reason —
    [license-allowlist.json](../../license-allowlist.json). Each entry's
    declared `license` is cross-checked against what is actually installed,
    so a stale entry (dependency removed, or its license changed) fails as
    an "unused exception" instead of silently staying valid.
  - Verified with a throwaway script against three scenarios (not committed):
    a genuinely unused/stale exception, real violations with no exceptions,
    and an exception with the wrong `license` recorded (correctly reported
    as both a new violation *and* a stale exception). All three failed with
    exit 1 and a clear message; the real allowlist passes with exit 0.
  - Two real, legitimate exceptions found scanning the current dependency
    tree and documented in the allowlist: `minimatch` (BlueOak-1.0.0, a
    modern permissive license) and `caniuse-lite` (CC-BY-4.0, browser
    compatibility *data*, not code, pulled in by Browserslist — attribution
    only, satisfied by keeping the package's license file intact).

### P0-09 · CI workflow
- **Type:** infra · **Package:** `.github/` · **Size:** M
- **Depends on:** P0-02, P0-05, P0-06, P0-08
- **Done when:**
  - [x] On every PR: install, lint, typecheck, test, build, license check —
    [.github/workflows/ci.yml](../../.github/workflows/ci.yml). Also runs
    `format:check` and `test:coverage` (uploaded as an artifact), fulfilling
    the "generated in CI" half of P0-06 that was deferred here.
  - [x] pnpm store and Turbo cache are cached between runs —
    `pnpm/setup@v3`'s `cache: true` handles the pnpm store; `actions/cache`
    handles Turborepo's local `.turbo` cache (no remote cache is configured,
    so this is what makes CI reuse results across runs, not just within one).
  - [x] Main branch protected: CI must pass — the repo is now pushed to
    [github.com/luizGTogni/scenith-render](https://github.com/luizGTogni/scenith-render)
    (public); the `CI` workflow ran for real on push (1m11s, all green:
    https://github.com/luizGTogni/scenith-render/actions/runs/36948468240).
    Branch protection on `main` set via `gh api .../branches/main/protection`:
    required status check `lint, typecheck, test, build, license check`
    (strict — branch must be up to date), force pushes and deletions
    disabled. `enforce_admins` is **off**: the first push with it `true`
    was correctly rejected (no commit can have a passing check before it is
    pushed somewhere), and this is still a single-maintainer repo pushing
    straight to `main` rather than through PRs — `enforce_admins: true`
    would make every push impossible. The check still gates anyone merging
    through a pull request. Revisit once this repo takes outside
    contributions. Verified by reading the protection back.
  - Verified locally, running the exact sequence from the workflow
    (`pnpm install --frozen-lockfile` through `pnpm test:coverage`, from a
    cleared `.turbo` cache): all green. Then confirmed for real on GitHub
    (see above) — not just locally.
  - Workflow validated with `actionlint` (no local install needed — ran the
    released binary directly): 0 errors.
  - Switched to `pnpm/setup@v3` instead of the more commonly documented
    `pnpm/action-setup` + `actions/setup-node` pair: one step installs pnpm
    (from `packageManager` in `package.json`) *and* Node.js (auto-detected
    from `.nvmrc`), with built-in pnpm-store caching.

### P0-10 · Playground app
- **Type:** infra · **Package:** `apps/playground` · **Size:** S
- **Depends on:** P0-04
- **Refs:** [ADR 0003](../decisions/0003-vite-as-bundler.md)
- **Done when:**
  - [x] Vite + React 19 app that imports workspace packages with hot
    reload — [apps/playground](../../apps/playground) (`@scenith-render/playground`,
    private). `pnpm --filter @scenith-render/playground dev` starts Vite; `src/App.tsx`
    imports and renders `@scenith-render/core`'s placeholder, proving a real
    cross-package import resolves (not a copy-pasted value). ESLint
    environment is `"browser"` with `allowedInternalDeps` listing all 9
    product packages, since a sandbox isn't meant to have a constrained
    dependency graph like a library does.
  - Verified for real, not just configured: started the dev server, `curl`
    confirmed React Fast Refresh is injected and TSX is transpiled; editing
    `App.tsx` live-updated the served module immediately (own-source hot
    reload). `pnpm build` produces a working production bundle.
  - **Real nuance found and worth recording:** editing `@scenith-render/core`'s
    `src/index.tsx` alone does **not** update the playground. `exports` in
    every package points at `dist/`, so Vite resolves and serves the *built*
    output (`/@fs/.../packages/core/dist/index.js`) — confirmed by reading
    what it actually served. Running `pnpm --filter @scenith-render/core build`
    updates the content Vite serves immediately (no dev-server restart
    needed), so the real inner loop today is **edit → build → see it**, not
    continuous live cross-package reload — no package has a `tsup --watch`
    "dev" script yet for that. Good enough for Phase 0; worth a `dev` script
    per package once there's enough real code to make the extra step
    annoying (not filed as a new task — small enough to fold into whichever
    phase feels the pain first).
  - Pinned `vite` to `8.3.1` (not the `8.3.2` that `pnpm add` picked) since
    it was too recently published for pnpm's supply-chain policy — same
    situation as `globals` in P0-05. This time a *second*, legitimately
    unavoidable instance of `vite@8.3.2` remained, pulled in transitively by
    `vitest` itself (`@vitest/mocker`) — confirmed with `pnpm why vite`. Kept
    that one `minimumReleaseAgeExclude` entry, with a comment explaining why
    it's a real exception rather than one we engineered around.
  - **A real, repo-wide bug found via CI, not locally.** The pipeline passed
    on this machine but `@scenith-render/playground`'s lint failed on GitHub Actions
    with `@typescript-eslint/no-unsafe-call` on `corePlaceholder()`. Cause:
    `turbo.json`'s `lint` task had no `dependsOn`, so on a genuinely fresh
    checkout (`dist/` is gitignored, never committed) nothing built
    `@scenith-render/core` before linting its *consumer* — type-aware linting
    couldn't resolve `@scenith-render/core`'s types (its `exports` point at
    `dist/*.d.ts`), so the import fell back to `any`. It passed locally only
    because `dist/` already existed from manual testing earlier in this
    session, masking the bug. This wasn't playground-specific: the same
    failure will hit any product package the moment it imports another one
    (Phase 1 onward, per the dependency graph in
    [04](../04-packages.md#dependency-graph)). Fixed by adding
    `"dependsOn": ["^build"]` to the `lint` task, matching `typecheck`/`test`
    — verified by wiping every `dist/` and `.turbo` and re-running `pnpm
    lint` alone: Turbo now builds `@scenith-render/core` first, automatically.

### P0-11 · CONTRIBUTING and PR template
- **Type:** docs · **Package:** root · **Size:** S
- **Depends on:** —
- **Refs:** [11](../11-legal-and-clean-room.md), [ADR 0010](../decisions/0010-own-api-vocabulary.md)
- **Done when:**
  - [x] CONTRIBUTING explains setup, clean-room rules, naming policy,
    changesets (commit style already there) —
    [CONTRIBUTING.md](../../CONTRIBUTING.md): new "Setup" (prerequisites,
    common commands, FFmpeg note), "Clean room and naming" (summarizes
    [doc 11](../11-legal-and-clean-room.md) and
    [ADR 0010](../decisions/0010-own-api-vocabulary.md)) and "Pull requests"
    sections, ahead of the existing commit-message and versioning sections.
  - [x] PR template has: sources used (provenance), naming check, docs
    updated, tests added —
    [.github/PULL_REQUEST_TEMPLATE.md](../../.github/PULL_REQUEST_TEMPLATE.md),
    reusing the exact
    [Definition of Done](README.md#definition-of-done-every-task) checklist
    every task is already held to, instead of inventing a second, separately
    maintained list that could drift from it.
  - Checked every new relative link and `#anchor` by grepping the target
    files' real headings (`docs/tasks/README.md#definition-of-done-every-task`,
    `docs/11-legal-and-clean-room.md#api-naming-policy`,
    `CONTRIBUTING.md#versioning-changesets`): all resolve.

### P0-12 · Reserve npm scope and check trademark
- **Type:** infra · **Package:** — · **Size:** S
- **Depends on:** —
- **Refs:** [11 — trademark](../11-legal-and-clean-room.md#trademark)
- **Done when:**
  - [x] `@scenith` npm organization created (or an alternative scope chosen
    and docs updated).
  - [x] Trademark search for "Scenith" in software classes done; result
    noted.
  - **What actually happened (the project was renamed twice in this task):**
    1. The project was originally named **Kairon** / **Kairon Render**.
       Checking npm (`registry.npmjs.org/-/org/<scope>/package`, no auth
       needed) found **`@kairon` already taken** — by an unrelated product,
       `heykairon` (a LinkedIn-outreach/MCP tool) — which had already
       published `@kairon/cli`, the exact package name planned for our CLI.
    2. Informal web research (not a formal trademark search) for "Kairon" in
       software then surfaced a second, more significant prior user:
       **[Kairon](https://github.com/digiteinfotech/kairon)**, an established
       open-source conversational-AI/chatbot platform (Apache 2.0, GitHub +
       ProductHunt presence) by digiteinfotech/NimbleWork. No evidence of
       either party holding a *registered* trademark was found, but prior
       use in commerce can itself create common-law trademark rights in the
       US.
    3. First decision (asked the user rather than deciding unilaterally,
       since this touches branding across the whole project): keep the name
       **"Kairon Render"**, move only the npm scope to **`@kairon-render`**.
       Renamed all 13 workspace packages and every `@kairon/` reference
       across the repo (~95 files) to `@kairon-render/`.
    4. The user then asked for other name ideas outright — the scope
       workaround didn't remove the underlying collision risk with the real
       "Kairon" chatbot platform. Researched alternatives (Reelix: a real
       GitHub user plus ~8 small unrelated hobby repos already using the
       name, moderate risk; **Scenith**: no npm scope, package, GitHub user
       or org, and no software/company using the name — the only hit was an
       unrelated biology lab-method acronym, SCENITH, in an entirely
       different field). The user picked **Scenith**.
    5. **Full rename, product name and all:** "Kairon" → "Scenith" and
       "Kairon Render" → "Scenith Render" everywhere — package names,
       npm scope (`@kairon-render` → `@scenith-render`), the `KaironError`
       type, the `KAIRON_E_*` error code prefix, the `.kairon/` cache
       directory, the `kairon`/`kairon.config.ts` CLI command and config
       file name, every doc, the GitHub repository itself
       (`luizGTogni/kairon-render` → `luizGTogni/scenith-render`, via
       `gh repo rename`, which leaves GitHub's automatic redirect from the
       old name), and the git remote. The local project directory on disk
       was deliberately **not** renamed — that's the user's own filesystem
       layout to change if they want to, not something to do silently out
       from under an active session.
  - **A bug the rename itself introduced, caught before committing:** a
    blind text replace cannot tell "our own old name" from "a quote about
    someone else's name that didn't change." It corrupted the history above
    — e.g. "an established open-source 'Kairon' platform... predates us"
    became "...'Scenith' platform... predates us", which is simply false:
    digiteinfotech's platform is still called Kairon. Found by rereading
    this file's own diff after the bulk replace, not by any automated
    check, and fixed by hand, in this section and in
    [P6-01](phase-6-release.md).
  - Verified for real after the full rename: clean reinstall (`rm -rf
    node_modules */*/node_modules */*/dist .turbo pnpm-lock.yaml && pnpm
    install`), then `pnpm build && typecheck && lint && test &&
    check-licenses && format:check` — all green locally and confirmed again
    on GitHub Actions under the renamed repository.
  - **Caveat, stated plainly:** none of this — either naming pass — was a
    professional trademark search (USPTO TESS, EUIPO, common-law/state
    search) or legal advice, consistent with
    [doc 11](../11-legal-and-clean-room.md)'s own disclaimer. A real search,
    and a lawyer's read on the digiteinfotech Kairon prior-use history
    specifically (relevant even now, as the reason this rename happened),
    belongs before any public launch, trademark filing or domain purchase
    — tracked in [P6-01](phase-6-release.md).

### P0-13 · ADR: error model and shared isomorphic code
- **Type:** adr · **Package:** — · **Size:** S
- **Depends on:** —
- **Refs:** [09 — errors](../09-api-design.md#errors-and-warnings), [04](../04-packages.md)
- **Why now:** `ScenithError` is needed by `schema` (anywhere), `core` (browser) and `renderer` (Node). The docs do not say where it lives.
- **Decide:**
  - Where shared isomorphic code lives: inside `@scenith-render/schema` root, or a new small `@scenith-render/shared` package.
  - `ScenithError` shape, code naming (`SCENITH_E_<AREA>_<NAME>`), warnings vs errors.
  - Where the error code catalog is defined so docs can be generated from it.
- **Done when:**
  - [x] ADR accepted; [04](../04-packages.md) and [09](../09-api-design.md) updated.
  - **Decided:** [ADR 0011](../decisions/0011-error-model-and-shared-package.md) —
    a new, dependency-free `@scenith-render/shared` package (not
    `@scenith-render/schema`, which would have created a `core` ↔ `schema`
    cycle: `schema/react` already depends on `core`). It holds
    `ScenithError` (fatal, thrown), the distinct non-thrown `ScenithWarning`
    shape, and `defineError`/`defineWarning` helpers that register codes
    into a catalog (`describeErrorCatalog()` /
    `describeWarningCatalog()`) read by
    [P6-04](phase-6-release.md#p6-04--error-code-catalog-page). Codes stay
    declared next to the code that raises them (`SCENITH_E_<AREA>_<NAME>` /
    `SCENITH_W_<AREA>_<NAME>`), not centralized in `shared` itself.
  - [04](../04-packages.md) updated: repository layout, dependency graph,
    environment-boundaries table and a new `@scenith-render/shared`
    responsibilities section, plus `core`'s dependency line.
  - [09](../09-api-design.md) updated: the Errors section now covers both
    `ScenithError` and `ScenithWarning`, the `defineError`/`defineWarning`
    idiom, and the catalog.
  - Scaffolding the actual `packages/shared` package (tsconfig, tsup,
    lint, workspace entry) is implementation, not part of this ADR task —
    it lands with whichever Phase 1 task first needs to throw a
    `ScenithError` (earliest candidate: P1-14, Holds).
