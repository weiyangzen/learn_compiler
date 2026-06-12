# Research: sources/rust/src/librustdoc/clean/cfg.rs

## Purpose
This module represents, combines, simplifies, extracts, and renders `#[doc(cfg(...))]` and auto-cfg information for rustdoc. It turns compiler cfg attributes into human-readable availability messages and tracked cfg state.

## Important APIs/data structures
`Cfg(CfgEntry)` wraps `rustc_hir::attrs::CfgEntry`; equality must use `is_equivalent_to` because spans are embedded. `Cfg` exposes `render_short_html`, `render_long_html`, `render_long_plain`, `simplify_with`, and `inner`. Operator impls for `Not`, `BitAnd`, and `BitOr` model cfg negation, conjunction, and disjunction while removing duplicates. `CfgInfo` tracks hidden cfgs, current cfg, whether auto-cfg is active, and whether the parent used doc-cfg. `extract_cfg_from_attrs` is the main extraction function.

## Control flow
Rendering delegates to a `Display` wrapper with `ShortHtml`, `LongHtml`, or `LongPlain` formatting and special human-readable names for common targets, architectures, environments, endian values, pointer widths, and target features. Extraction first honors explicit `doc(cfg(...))`, otherwise accumulates traced `cfg` and `target_feature` attributes when auto-cfg is active. `doc(auto_cfg(...))` hide/show state updates the hidden cfg set and can emit conflicts when the same cfg is hidden and shown on one item. Hidden cfg entries are stripped before returning an `Arc<Cfg>`.

## Dependencies
The module depends on rustc HIR attributes, `CfgEntry`, `CfgHideShow`, `HideOrShow`, `TyCtxt` diagnostics, `Symbol`, target specs, `ThinVec`, `FxHashMap`, `FxHashSet`, itertools, and rustdoc display/HTML escaping helpers.

## Integration points
Cleaning code calls `extract_cfg_from_attrs` while building item attributes. Renderers use `Cfg` strings for availability badges and descriptions. `inline.rs` uses the extraction path when merging original item attributes with re-export attributes.

## Risks
Span-sensitive equality is a major trap; direct `==` on `CfgEntry` would be wrong outside tests. Human-readable target mappings can become stale as targets evolve. Auto-cfg hide/show conflict diagnostics depend on per-item tracking maps and must preserve spans. The FIXME for `CfgEntry::Version` means version cfg display/stripping is not fully handled.

## Test/build signals
The sibling `cfg/tests.rs` unit tests cover boolean operations, rendering, and simplification. Broader rustdoc UI tests should catch changed availability text or cfg extraction behavior.
