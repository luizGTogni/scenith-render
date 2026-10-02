# 0012 — Scene versioning and migration policy

- **Status:** Accepted
- **Date:** 2026-10-02
- **Refines:** [0005](0005-json-scene-schema.md) (the schema is versioned),
  [0009](0009-scene-first.md) (the scene as a long-lived, stored document)

## Context

[08 — Scene Schema](../08-scene-schema.md) lists "versioned" as a design
goal and shows `"version": "1"` in the example, and [03 —
Architecture](../03-architecture.md#cross-cutting-concerns) already says
package and scene versions are separate axes. None of that says what a
`version` actually is, which changes require bumping it, how `migrateScene`
turns an old scene into a current one, or for how long an old `version` is
still accepted.

This matters more here than in a typical app: a scene is meant to sit in an
editor's or a backend's database for years ([01](../01-vision.md#who-it-is-for)).
A scene written against v1 of the schema must still load correctly after
the schema has moved on to v9, with no one around who remembers what v1
meant.

## Decision

### `version` is a single incrementing integer, as a string

```jsonc
{ "version": "1", "settings": { ... }, ... }
```

Not semver (`"1.2.0"`). A scene is one evolving document shape, not a
package with independently meaningful major/minor/patch axes — the only
question `migrateScene` ever needs answered is "what is the next version
after this one," and a flat integer makes that a simple increment. It is a
string, not a JSON number, so every tool and diff treats it as an opaque
identifier (no float rounding, no `"1"` vs `"1.0"` ambiguity).

### Compatible vs. breaking

A change ships **without** a new `version` when every existing, valid scene
still validates and renders identically under it:

- A new optional field (on settings, track, clip, asset or clip props)
  with a default that reproduces the old behavior when absent.
- A new clip type, easing kind, or transition preset — scenes that don't
  use it are untouched.
- Widening a validation rule (accepting values that used to be rejected).

A change needs a new `version` and a migration step as soon as an existing,
valid scene would change meaning or stop validating:

- Renaming a field, a clip type, or a prop.
- Changing a field's type or semantics (e.g. a position moving from pixel
  to normalized coordinates).
- Changing a default in a way that changes rendered output for scenes that
  relied on the old one.
- Removing a field or a clip type.
- Narrowing validation (making an optional field required, shrinking a
  range) — a scene valid under the old schema might fail the new one.

### Migrations are a chain of single-step, pure functions

Each breaking change adds exactly one migration, from the version it
introduces back to the one before it:

```ts
function migrate_v1_to_v2(scene: SceneV1): SceneV2 { ... }
function migrate_v2_to_v3(scene: SceneV2): SceneV3 { ... }
```

`migrateScene(json)` reads `json.version`, then folds the matching
functions in order up to the current version. Each step is small, pure,
independently unit-tested against a fixture scene at its starting version
— the same determinism discipline as everything else in the runtime
([02](../02-core-concepts.md#determinism-rules)), applied to data instead
of frames. A scene whose `version` is newer than anything the running
`@scenith-render/schema` knows about is not guessed at: `migrateScene`
reports `SCENITH_E_SCHEMA_UNKNOWN_VERSION`
(see [ADR 0011](0011-error-model-and-shared-package.md)) rather than
silently passing it through or downgrading it.

### Old versions are never dropped quietly

Every migration function ever shipped stays in the chain. `@scenith-render/schema`
does not stop accepting a `version` just because it is old — a scene
written years ago against v1 must still migrate cleanly today. Dropping
support for a version is itself a deliberate, breaking change to the
*package* (not a routine cleanup), gated by whatever package-level semver
policy [P6-06](../tasks/phase-6-release.md#p6-06--versioning-and-upgrade-policy)
settles on, and documented as its own decision when it actually happens —
not something this ADR pre-authorizes.

### Scene version and package version are unrelated axes

Confirms and sharpens [03](../03-architecture.md#cross-cutting-concerns):
the scene's `version` and the shared `@scenith-render/*` package version
(one fixed Changesets group, [P0-07](../tasks/phase-0-foundation.md)) move
independently. A single package release supports every scene `version`
ever shipped at once (per the rule above); bumping the scene `version`
does not by itself force any particular package version bump, and shipping
a new package version (a bug fix, a new clip type) does not imply the
scene format changed at all.

## Alternatives considered

- **Semver for `version`** (`"1.4.0"`) — gives a cheap-looking way to
  signal "additive" vs "breaking," but scenes don't have independent
  features to count the way packages do, and it invites exactly the
  question this ADR exists to avoid: what does a scene "minor bump" mean,
  and does `migrateScene` need to handle `1.3.x` differently from `1.4.x`.
  A flat integer makes the migration chain the only source of truth.
- **No explicit migrations — always accept "loose" JSON** — lets any
  reasonably-shaped object through via defaults/coercion, avoiding a
  migration chain entirely. Rejected: it cannot express an actual
  breaking change (a rename, a semantics change), and failures would show
  up as silently wrong renders instead of a clear validation error.
- **Deprecate and drop old versions on a fixed schedule** (e.g. "supported
  for 2 years") — simpler to reason about and bounds the size of the
  migration chain, but contradicts scenes being long-lived, storable
  documents ([0009](0009-scene-first.md)): a host application cannot
  promise its users' years-old projects keep rendering if Scenith can
  unilaterally expire them on a clock no one agreed to.

## Consequences

- + `migrateScene` is a short, testable chain, not a big conditional on
  "what version is this and what might be in it."
- + Old scenes are a permanent liability the package deliberately carries,
  not an accident — matches the product's "scene first" promise.
- + No ambiguity about whether a given change needs a version bump: the
  rule is "does any existing valid scene change meaning," not a judgment
  call per PR.
- − The migration chain only grows; very old steps may eventually cover
  shapes no one has used in years, with real maintenance cost that has to
  be paid deliberately (per the package-version gate above) rather than
  never.
- − Contributors must think in terms of "which existing scenes does this
  affect" for every schema change, which is a genuine discipline, not a
  free lunch.
