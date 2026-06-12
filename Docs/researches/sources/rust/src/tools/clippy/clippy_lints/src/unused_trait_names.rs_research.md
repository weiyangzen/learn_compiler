# Research: sources/rust/src/tools/clippy/clippy_lints/src/unused_trait_names.rs

## Purpose
This file implements `UNUSED_TRAIT_NAMES`, a restriction lint that suggests `use Trait as _` when a trait import is only needed anonymously for method resolution.

## Important APIs/Data Structures
- `UnusedTraitNames` stores the configured MSRV.
- `check_item` matches single `use` items that resolve to traits and are marked by rustc as maybe unused trait imports.
- Suggestions rewrite the final imported segment to `<Trait> as _`.

## Control Flow
The late pass checks non-expanded single imports, excludes imports already using `_`, verifies the type namespace resolves to a trait, checks rustc's `maybe_unused_trait_imports`, requires module-only visibility, recovers the final segment snippet, verifies MSRV support for underscore imports, and skips proc-macro identifiers before emitting a machine-applicable suggestion.

## Dependencies
It uses Clippy config/MSRV utilities, proc-macro detection, snippets, rustc HIR use-item metadata, type namespace resolution, visibility, and `kw::Underscore`.

## Integration Points
The lint depends directly on rustc resolution data for unused trait imports and on Clippy's MSRV gate for underscore imports. It is scoped to private module imports to avoid changing public API surface.

## Risks
Resolution metadata is central; if rustc changes how it records maybe-unused trait imports, behavior can shift. The lint deliberately ignores public/re-exported imports and proc-macro origins to avoid unsafe rewrites.

## Test/Build Signals
Tests should include anonymous-only trait imports, direct path uses of the trait, public imports, imports already using `_`, MSRV gating, and proc-macro generated imports. Build signals include rustc resolution or visibility API changes.
