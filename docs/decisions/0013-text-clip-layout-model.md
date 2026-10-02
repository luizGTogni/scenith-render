# 0013 — Text clip layout model

- **Status:** Accepted
- **Date:** 2026-10-02
- **Refines:** [08](../08-scene-schema.md#shape) (the `text` clip props),
  [02](../02-core-concepts.md#units) (unit rules)

## Context

[08 — Scene Schema](../08-scene-schema.md#shape) shows a minimal `text` clip
(`text`, `fontSize`, `color`, `position`) but does not define the rest of
its props: a text box (width, alignment, what `position` anchors to),
wrapping, auto-fit to the box, line height, letter spacing, stroke, shadow
or a background box. [12 — Captions](12-captions.md#word-states-and-styling)
already lists a very similar style vocabulary (`fontFamily`, `fontSize`,
`fontWeight`, `lineHeight`, `strokeColor`, `strokeWidth`, `shadow`, `box`)
for word styling, so whatever `text` decides should share names with it,
not invent a second vocabulary for the same concepts.

[P1-19](../tasks/phase-1-scene-runtime-and-player.md#p1-19--text-clip-type)
(the `text` clip type) and [P1-27](../tasks/phase-1-scene-runtime-and-player.md)
(the phase's exit demo, which needs animated text) both need this settled
first.

## Decision

### Props

```ts
interface TextProps {
  text: string;

  // Typography — all pixel-based (see "Units" below)
  fontFamily?: string;                        // default: a built-in fallback font
  fontSize?: number;                          // default: 48
  fontWeight?: number;                        // 100–900, default: 400
  color?: string;                             // default: "#fff"
  lineHeight?: number;                        // unitless multiplier of fontSize, default: 1.2
  letterSpacing?: number;                     // default: 0
  strokeColor?: string;
  strokeWidth?: number;                       // default: 0 (no stroke)
  shadow?: { color: string; blur: number; offsetX: number; offsetY: number };
  background?: { color: string; padding: number; radius: number };

  // Box and placement
  position?: { x: number; y: number; unit?: "normalized" | "px" }; // default: { x: 0.5, y: 0.5 }
  anchor?: Anchor;                            // default: "center"
  align?: "left" | "center" | "right";        // default: "center"
  width?: number;                             // normalized 0–1 (px opt-in), default: 0.8
  maxLines?: number;                          // default: unlimited
  fit?: "overflow" | "shrink";                // default: "overflow"
}

type Anchor =
  | "top-left" | "top-center" | "top-right"
  | "center-left" | "center" | "center-right"
  | "bottom-left" | "bottom-center" | "bottom-right";
```

### What `position` anchors to

`anchor` names which point of the text box sits at `position`. A 3×3 grid
(the same model as a typical editor's anchor-point picker), independent of
`align`: `anchor` places the *box*, `align` sets how lines align *inside*
it. `width` extends from `position.x` according to the anchor's horizontal
component — rightward for `*-left`, leftward for `*-right`, centered for
`*-center` — so the existing example
(`position: { x: 0.5, y: 0.3 }`, no `anchor`) keeps meaning exactly what it
already implies: a box horizontally centered on the midline, 30% down.

The box has a `width` but no `height`: it grows downward from its anchored
top as lines wrap, since fixing both axes raises a overflow question
(clip? scroll? neither is meaningful for a still frame) that `fit` and
`maxLines` already answer more directly.

### Wrapping and auto-fit

Text wraps at `width`. `fit` decides what happens when it still doesn't
fit `maxLines` (if set):

- `"overflow"` (default) — the box grows past `maxLines`; nothing is
  hidden or resized.
- `"shrink"` — `fontSize` is reduced in a deterministic search (same
  layout math in the player and the renderer, per
  [02 — determinism](../02-core-concepts.md#determinism-rules)) down to a
  floor of half the authored `fontSize`, until the wrapped text fits
  `width` and `maxLines`. If it still doesn't fit at the floor, it
  overflows and a `SCENITH_W_TEXT_OVERFLOW` warning is reported
  (see [ADR 0011](0011-error-model-and-shared-package.md)) — never a hard
  error, since a slightly-too-long title is a content problem, not a
  broken render.

### Units: typography stays in pixels

[02 — Units](../02-core-concepts.md#units) defaults positions and sizes to
normalized 0–1 so a scene adapts to a different aspect ratio. That rule is
for *layout* — where things sit and how wide a box is (`position`, `width`,
same as captions' existing `maxWidth`). It does not extend to typographic
metrics: `fontSize`, `letterSpacing`, `strokeWidth` and `shadow`'s
`blur`/`offsetX`/`offsetY` are always plain pixel numbers in the
composition's own authored resolution (the same space as `settings.width`/
`settings.height`), with no normalized alternative.

Reasons:

- A font size has no natural axis to normalize against on its own — 0.05
  of width, height, or the diagonal all give a different answer, and
  picking one would be arbitrary where pixels are not.
- It matches what is already shipped in the docs: `text`'s own
  `fontSize: 96` and captions' `fontSize: 72`
  ([12](12-captions.md#input-word-timings)) are already plain pixel
  numbers, not fractions — this ADR keeps that, rather than reworking it.
- The whole stage (text included) is laid out once at the composition's
  authored resolution and then scaled uniformly by the player/renderer for
  display ([09](../09-api-design.md#scenith-renderplayer)) — a pixel
  `fontSize` already scales with everything else on screen through that
  single transform, the same way a pixel `position` would.

### Shared vocabulary with captions

`fontFamily`, `fontSize`, `fontWeight`, `lineHeight`, `letterSpacing`,
`strokeColor`, `strokeWidth` and `shadow` are the same names and shapes in
`text` and in captions' base style
([12](12-captions.md#word-states-and-styling)) — one typography vocabulary
for both, not two. Captions' background-pill style field, currently named
`box`, is renamed to `background` (same `{ color, padding, radius }` shape)
so it doesn't collide with the *layout* box this ADR defines for `text`;
[12](12-captions.md) is updated to match, since nothing has been
implemented against the old name yet.

## Alternatives considered

- **CSS-style box (`top`/`left`/`width`/`height`, `textAlign`, `transform-origin`)**
  — familiar to web developers, but pulls in a larger, messier vocabulary
  (box-sizing, overflow, writing modes) for a feature that only needs a
  placement point, a wrap width and a line alignment. Also sits closer to
  copying a specific framework's API than Scenith's own vocabulary
  ([ADR 0010](0010-own-api-vocabulary.md)).
- **Normalize `fontSize` too (fraction of composition height)** — stays
  consistent with the general "sizes are normalized" rule, and has real
  precedent in subtitling style guides, but picking "height" as the
  reference axis is itself an arbitrary call the schema would have to bake
  in, and it breaks the `fontSize: 96` / `fontSize: 72` values the docs
  already show.
- **A fixed `height` on the text box instead of `maxLines`** — equally
  capable of bounding vertical growth, but invites an overflow question
  (clip vs. scroll) that doesn't have a sensible answer for a still frame;
  `maxLines` bounds the same thing in a unit (lines) that directly matches
  how `fit: "shrink"` decides whether text fits.

## Consequences

- + `text` and `captions` share one typography vocabulary; a future
  `defineClipType` author reads one set of names, not two.
- + `fit: "shrink"` and `SCENITH_W_TEXT_OVERFLOW` give predictable,
  non-fatal behavior for the most common failure (a title too long for
  its box) instead of silent clipping or a hard error.
- + No change needed to the `fontSize` values already shown in [08](../08-scene-schema.md)
  or [12](12-captions.md) — only captions' `box` style field is renamed.
- − Two closely related concepts — `anchor` (box placement) and `align`
  (in-box line alignment) — must both be learned; conflating them into one
  field was considered and rejected as less flexible (see "what `position`
  anchors to" above), but it is one more name than the minimum.
- − `fit: "shrink"`'s binary search adds a small, deterministic layout cost
  to any clip that uses it; bounded by the fixed floor (half the authored
  `fontSize`), so it cannot loop unboundedly.
