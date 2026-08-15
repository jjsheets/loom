# Bevy ecosystem research: UI and game-design crates

Research pass done August 2026, targeting Bevy's current 0.18/0.19 release
cycle. Focus areas: general-purpose crates that pair well with Bevy for game
design, and a deep dive on immediate-mode UI — specifically whether a
themeable, SVG/vector-driven, parametric widget-skinning system already
exists in the ecosystem or would need to be built.

## 1. Immediate-mode UI

### The mainstream answer: egui + bevy_egui

[egui](https://github.com/emilk/egui) via
[bevy_egui](https://github.com/vladbat00/bevy_egui) is the dominant
immediate-mode UI in the Bevy ecosystem, by a wide margin. It's mature,
well-documented, actively maintained, cross-platform (including web), and
supports multiple windows and custom paint callbacks.

Theming:
- `egui::Style` / `egui::style::Visuals` expose colors, per-widget-kind
  rounding, stroke widths, and spacing as data you can swap wholesale.
- [catppuccin-egui](https://github.com/catppuccin/egui) — drop-in palette
  swap (Frappé/Latte/Macchiato/Mocha).
- `egui-thematic` — more exhaustive theme config, covering ~73 visual
  properties (rounding, border width, spacing, etc.) in one struct.
- `egui-aesthetix` — another full-theme-swap crate.

SVG support: `egui_extras`'s `svg` / `all_loaders` features load `.svg`
files as images via `resvg`/`usvg`, with size-hint-based rasterization that
preserves aspect ratio. This is good for icons and static art dropped into
a layout, but each rendered size is a rasterized texture — it is not a live,
resolution-independent, parametric skin system. `egui::Painter` does accept
arbitrary vector `Shape::Path`/Bezier draws, so hand-rolled parametric
widget chrome (e.g. a superellipse button whose corner radius, stroke width,
and fill are theme parameters) is possible, but it's DIY on top of egui, not
a packaged feature.

**Verdict:** best ecosystem, best docs, best tooling (see
`bevy-inspector-egui` below), solid theming — but not natively
SVG-defined/parametric out of the box.

### Bevy-native alternatives (mostly retained-mode, or hybrids)

- **bevy_feathers** — official, new as of Bevy 0.18, theming-first widget
  toolkit intended for the future Bevy Editor/inspector tooling. Retained
  mode, still behind an experimental feature flag with an API that's
  expected to change significantly. Worth watching, not yet a general
  UI answer. (There's also an open upstream discussion —
  bevyengine/bevy#21030 — about adding an egui-like immediate-mode API
  directly to `bevy_ui` itself.)
- **sickle_ui** — widget library built on `bevy_ui`, with a builder API and
  "data-driven skins." Closest existing thing to theme-by-data in a
  Bevy-native, retained-mode package.
- **bevy_lunex** — a newer, path-based retained layout engine with
  world-space UI support (UI attached to 3D objects in-scene).
- **woodpecker_ui** — reactive, ECS-first successor to `kayak_ui`, renders
  through **Vello**. That's the notable part: widget chrome is drawn as
  vector paths every relevant frame rather than baked into raster
  textures, which is philosophically the closest existing Bevy-native
  framework to what you're describing. Smaller community than egui.

### The vector/parametric rendering building blocks

These aren't full UI frameworks, but they're the actual technology that
makes "SVG-like, parametric, theme-driven" widget skinning possible:

- **Vello** (`linebender/vello`) — GPU compute-centric 2D vector renderer.
  Draws paths/fills/strokes directly and is resolution-independent; this is
  the piece that removes "rasterize an SVG asset per size" from the
  equation entirely.
- **bevy_vello** — Bevy integration for Vello: renders Scenes, SVG files,
  Lottie animations, and text in 2D, 3D, or UI space.
- **bevy_vello_graphics** — ECS components (`Rect`, `Circle`, Bezier
  `Path`, `Line`) with `Fill`/`Stroke` wrappers on top of `bevy_vello` —
  i.e. literally parametric shape components.
- **bevy_vector_shapes** — lighter-weight, shader-based (not GPU-compute)
  immediate-mode-style shape drawing: rects with independent per-corner
  radii, arcs, lines, regular polygons, fill/stroke/texture. A good,
  cheaper building block than full Vello if you just need to paint
  parametric widget skins every frame.
- **bevy_svg** — loads and tessellates real `.svg` files (via `usvg` +
  `lyon`) into meshes, for genuinely vector (not rasterized) SVG asset
  rendering in 2D/3D.
- **bevy_resvg** — simpler alternative that rasterizes SVGs via `resvg` to
  a texture; less flexible than `bevy_svg`/`bevy_vello` but lower effort.
- **kurbo** / **peniko** (Linebender) — the curve-math and styling
  primitives underneath Vello and Xilem. This is the library you'd reach
  for directly if hand-building a parametric shape/theme system (e.g.
  generating a squircle path from a "corner smoothing" parameter, or
  varying stroke width by interaction state).

### Does the thing you want already exist?

**No — not as a packaged, drop-in immediate-mode crate.** The pieces are
all there and are high quality, but nobody has assembled "immediate-mode
UI, theme = data, widget skins = parametric vector paths (optionally
sourced from SVG)" into one library yet. Two realistic paths:

1. **egui + bevy_egui, extended.** Keep egui's mature layout/interaction/
   widget set, and hand-roll parametric widget chrome via `egui::Painter`
   custom shapes driven by a `Theme` struct that also feeds
   `egui::Style`/`Visuals`. Fastest to a working product; theming lives at
   two levels (native egui `Visuals` for stock look, custom `Painter` calls
   for parametric widgets you build yourself).
2. **bevy_vello / bevy_vector_shapes as the render backend.** Draw widget
   skins every frame from a system, parameterized by a `Theme` resource
   (corner radius, stroke, fill, gradient stops) instead of baked textures
   — genuinely DPI-independent and GPU-accelerated. `woodpecker_ui` already
   does a version of this for full widget state/behavior; you could adopt
   and extend it, or build a thinner bespoke immediate-mode layer directly
   on `bevy_vello` if `loom` wants its own opinionated feel. Smaller
   ecosystem, more assembly required, best fit for the stated goal.

For "SVG as source of truth, redrawn parametrically" specifically: that
exact workflow isn't solved off the shelf. The closest prior art is how
`resvg`/`usvg`/Vello already parse SVG into path data — you could reuse
that parsing step once (design tool exports SVG → parse to extract corner
radii, strokes, gradients) and store the result as your theme's parametric
description, then redraw via `kurbo`/Vello (or `bevy_vector_shapes`) at
runtime instead of re-rasterizing the file. That gets you "SVG-authored,
parametrically redrawn" widgets without literally re-rendering SVG assets
every frame.

## 2. Other crates that pair well with Bevy for game design

- **Physics:** `avian` (bevy-native, ECS-integrated, younger, fast-growing,
  approaching feature parity with rapier) vs. `bevy_rapier` (mature, proven,
  wraps the external `rapier` engine, keeps a separate physics
  representation projected onto ECS). Rapier for maturity, Avian for a more
  native-feeling, lower-overhead integration.
- **Input:** `leafwing-input-manager` — action-based input abstraction
  across keyboard/mouse/gamepad with rebinding support; close to a
  must-have for anything beyond a prototype.
- **Audio:** `bevy_kira_audio` — Kira-based, supersedes the built-in
  `bevy_audio` for spatial/dynamic audio needs.
- **Asset loading/state:** `bevy_asset_loader` — asset collections tied to
  app states, loading-screen patterns; used in nearly every real Bevy
  project.
- **Tilemaps:** `bevy_ecs_tilemap` (2D tilemaps, works well with LDtk/
  wave-function-collapse workflows), `bevy_ecs_ldtk` for LDtk level import.
- **Tweening/animation:** `bevy_tweening`.
- **Particles:** `bevy_hanabi` — GPU-driven particle system.
- **Debug/inspection:** `bevy-inspector-egui` — live entity/component
  inspector; it's egui-based, which is one more reason egui tends to end up
  in a Bevy project regardless of what powers the in-game UI.
- **Picking/interaction:** Bevy's built-in picking (`bevy_picking`, merged
  into core in recent releases) or `bevy_mod_picking` for older versions,
  for pointer/ray hit-testing against entities.

## Sources

- https://github.com/bevyengine/bevy/discussions/21030
- https://github.com/vladbat00/bevy_egui
- https://github.com/catppuccin/egui
- https://crates.io/crates/egui-thematic
- https://docs.rs/egui_extras
- https://github.com/StarArawn/woodpecker_ui
- https://crates.io/crates/sickle_ui
- https://hackmd.io/@bevy/HkjcMkJFC
- https://taintedcoders.com/bevy/ui
- https://crates.io/crates/bevy_feathers
- https://github.com/bevyengine/bevy/pull/19730
- https://github.com/linebender/bevy_vello
- https://github.com/voxell-tech/bevy_vello_graphics
- https://crates.io/crates/bevy_vector_shapes
- https://crates.io/crates/bevy_svg
- https://lib.rs/crates/bevy_resvg
- https://github.com/linebender
- https://linebender.org/
- https://taintedcoders.com/bevy/physics/avian
- https://github.com/Leafwing-Studios/leafwing-input-manager
- https://github.com/niklasei/bevy_kira_audio
- https://github.com/nolantait/awesome-bevy
