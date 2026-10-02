# 0011 — Error model and a shared isomorphic package

- **Status:** Accepted
- **Date:** 2026-10-02
- **Refines:** [09](../09-api-design.md#errors-and-warnings) (draft `ScenithError` shape)

## Context

[09 — API Design](../09-api-design.md#errors-and-warnings) sketches a `ScenithError`
class, but not where it lives. It is needed by code that runs in three
different places:

- `@scenith-render/schema` (root entry) — validation errors, anywhere.
- `@scenith-render/core` (browser) — e.g. a hold that never releases
  (`SCENITH_E_HOLD_TIMEOUT`).
- `@scenith-render/renderer` (Node) — e.g. FFmpeg not found
  (`SCENITH_E_FFMPEG_NOT_FOUND`).

The obvious place, `@scenith-render/schema`'s root entry, does not work: the
dependency graph ([04](../04-packages.md#dependency-graph)) already has
`@scenith-render/schema/react` depend on `@scenith-render/core` (for
`SceneView` and the built-in clip types). If `core` imported `ScenithError`
from `schema`, the two packages would depend on each other — a cycle the
graph forbids.

Two more things are undecided: the exact shape and code naming for
`ScenithError`, and whether non-fatal diagnostics (dev-mode determinism
warnings, out-of-range caption words) are the same kind of thing as a
thrown error.

## Decision

### A new package: `@scenith-render/shared`

A new, isomorphic package (no React, no DOM, no Node APIs) with **zero**
dependencies on other `@scenith-render/*` packages. It sits beneath every
other package in the dependency graph:

```
shared  ◄── core, schema, media, captions, transitions, player, bundler, renderer, cli
```

Any package may depend on `shared`; `shared` depends on none of them, so it
can never be part of a cycle. Today it holds exactly one thing: the
error/warning model below. It is not a dumping ground for "isomorphic
utilities" in general — another helper moves here only when a second real,
cross-boundary need for it shows up (see principle 6,
[01](../01-vision.md#principles)); until then it stays where it is used.

### `ScenithError`

```ts
class ScenithError extends Error {
  readonly code: `SCENITH_E_${string}`;
  readonly hint?: string;
  readonly frame?: number;
  readonly path?: string;
  override readonly cause?: unknown;
}
```

Thrown (Node, CLI) or surfaced through a rejected promise / the player's
error boundary (browser). It is always fatal: the operation that raised it
did not complete.

### Code naming and the catalog

Codes follow `SCENITH_E_<AREA>_<NAME>` (e.g. `SCENITH_E_HOLD_TIMEOUT`:
area `HOLD`, name `TIMEOUT`). `AREA` is the owning subsystem (`HOLD`,
`MEDIA`, `FFMPEG`, `CAPTION`, `SCHEMA`, ...), not the package name, since
one package can own several areas.

Each code is declared once, next to the code that raises it, with a
`defineError` helper exported from `@scenith-render/shared` — the same
`define*` idiom as `defineClipType` / `defineComposition` / `defineProject`
/ `defineTransition`:

```ts
// in @scenith-render/core, next to useHold()
export const HOLD_TIMEOUT = defineError({
  area: "HOLD",
  name: "TIMEOUT",
  summary: "A hold was not released before the frame's timeout.",
  hint: "Check the component that called useHold() and make sure release() always runs.",
});

throw new ScenithError(HOLD_TIMEOUT, { frame: 12, path: "tracks[0].clips[2]" });
```

`defineError` both builds the descriptor and registers it in a catalog kept
in `@scenith-render/shared`. The catalog is read-only to everyone else, via
`describeErrorCatalog()` — the same pattern `describeRegistry` already uses
for clip types ([04](../04-packages.md)). This is what
[P6-04](../tasks/phase-6-release.md#p6-04--error-code-catalog-page)
generates the error reference page from.

Declarations are colocated by design: error codes belong to the subsystem
that raises them, not to `shared`, which only supplies the mechanism.
The consequence is that the catalog is complete only once every package's
public entry point has been imported — true for a doc-generation script
that imports everything, not guaranteed at arbitrary runtime, so
`describeErrorCatalog()` is documented as a build-time tool, not a runtime
"list every possible error" API.

### Warnings are not errors

A warning is a non-fatal diagnostic — a dev-mode determinism violation
([02](../02-core-concepts.md#determinism-rules)), an out-of-range caption
word ([12](../12-captions.md)). It never stops anything and is never
thrown. It is plain data:

```ts
interface ScenithWarning {
  readonly code: `SCENITH_W_${string}`;
  readonly message: string;
  readonly hint?: string;
  readonly frame?: number;
  readonly path?: string;
}
```

Same grammar (`SCENITH_W_<AREA>_<NAME>`), declared with the sibling
`defineWarning`, registered in its own catalog section, delivered through
the existing structured-log channel ([03](../03-architecture.md)) or an
`onWarning`-style callback where an API already takes one — never raised as
an exception.

## Alternatives considered

- **`ScenithError` in `@scenith-render/schema` root** — the first guess;
  rejected because it creates the `core` ↔ `schema` cycle described above.
- **No shared package; each package defines its own minimal error class**
  — avoids a tenth package, but duplicates the catalog, lets codes drift
  between packages, and contradicts "error codes are documented and
  stable" ([09](../09-api-design.md#errors-and-warnings)).
- **One `severity: "error" | "warning"` field on a single class instead of
  two shapes** — fewer types, but blurs a real distinction: a warning must
  never be thrown, and a single class makes that only a convention, not
  something the type checker enforces. A `catch` written for real failures
  could silently also catch a misused warning.
- **One centralized catalog file in `shared` listing every code** —
  simpler to generate docs from (no import-order dependency), but moves
  ownership of every area's errors into a package that is supposed to know
  nothing about them, and turns every new error into an edit of a single,
  contended file.

## Consequences

- + One dependency-free package anchors the graph; every other package can
  throw or report diagnostics in one consistent, documented shape instead
  of inventing its own `Error` subclass.
- + The catalog is queryable, so the error reference page
  ([P6-04](../tasks/phase-6-release.md)) and a "every documented code still
  exists in code" check are both mechanical.
- + Fatal vs. non-fatal is a type distinction (`ScenithError` vs.
  `ScenithWarning`), not a convention to remember.
- − A tenth package to scaffold, build, lint and version (low cost: the
  Changesets fixed group and the environment-boundary lint rules already
  generalize to "all product packages").
- − The catalog is only complete once every package has been imported;
  anything that calls `describeErrorCatalog()` must do so after loading
  every package it cares about, not expect a static, always-complete list.
