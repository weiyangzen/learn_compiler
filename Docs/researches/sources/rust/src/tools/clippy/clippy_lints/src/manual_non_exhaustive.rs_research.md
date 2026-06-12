# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_non_exhaustive.rs

## Purpose
Detects public structs and enums that manually simulate non-exhaustiveness with a private unit field or hidden unit variant, and suggests `#[non_exhaustive]`.

## Important APIs/Data Structures
`MANUAL_NON_EXHAUSTIVE` is implemented by `ManualNonExhaustive { msrv, constructed_enum_variants, potential_enums }`. It stores hidden unit enum variants as candidates and records constructed variants in an `FxHashSet<LocalDefId>`.

## Control Flow
`check_item` first requires exported items and the `NON_EXHAUSTIVE` MSRV. For enums with more than one variant, it records exactly one `#[doc(hidden)]` unit variant if the enum lacks `#[non_exhaustive]`. For structs, it lints immediately when exactly one private field is `()`. `check_expr` records constructed hidden variants. `check_crate_post` emits enum diagnostics only for hidden variants never constructed in the crate.

## Dependencies
Uses effective visibility, `is_doc_hidden`, attribute lookup, HIR item and expression matching, `itertools::exactly_one`, source indentation helpers, and local def-id tracking.

## Integration Points
The lint spans item checking, expression checking, and crate-post processing. It integrates with rustc visibility and attribute systems and emits suggestions plus help labels for removing fields or variants.

## Risks
The enum heuristic avoids variants that are constructed locally, but hidden variants could still have semantic meaning. Struct detection is limited to a single private unit field among multiple fields. Suggestions are `MaybeIncorrect`.

## Test/Build Signals
Tests should cover exported vs private items, already non-exhaustive items, hidden enum variants constructed or unused, tuple and named structs, visibility combinations, indentation, and MSRV gates.
