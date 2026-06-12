# Research: sources/rust-clippy/clippy_lints/src/unused_trait_names.rs

## Purpose
Implements the `UNUSED_TRAIT_NAMES` restriction lint, suggesting `use Trait as _` when a private trait import is only needed for method resolution.

## Important APIs/Data Structures
`UnusedTraitNames` stores the configured MSRV. It inspects single `use` items, rustc's `maybe_unused_trait_imports`, visibility, path resolution, and snippet extraction.

## Control Flow
`check_item` filters out expansions and existing underscore imports, requires the import to resolve to a trait, checks rustc's maybe-unused trait import set, ensures module-only visibility, verifies the MSRV supports underscore imports, then suggests replacing the final imported name with `Trait as _`.

## Dependencies
Depends on `clippy_config`, `clippy_utils` diagnostics/MSRV/source/proc-macro helpers, rustc HIR use-item structures, resolver metadata, visibility, and keyword symbols.

## Integration Points
Integrates tightly with rustc import-resolution data instead of doing independent usage analysis. It is configuration-gated by MSRV and visibility-sensitive to avoid changing exported imports.

## Risks
The lint depends on rustc's maybe-unused import bookkeeping and can become stale if resolver behavior changes. Suggestions require reliable source snippets and avoid proc-macro spans.

## Test/Build Signals
UI tests should cover private trait imports, public imports, `as _`, MSRV gating, proc macros, and trait versus non-trait imports. Build signals include resolver API compatibility.
