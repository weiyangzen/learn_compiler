# Research: sources/rust-clippy/clippy_lints/src/matches/rest_pat_in_fully_bound_struct.rs

## Purpose
Detects struct or union patterns that bind every field and still include `..`, making the rest pattern redundant.

## Important APIs/Data Structures
The single entry point is `check`. It uses HIR `Pat`, `PatKind::Struct`, `QPath`, the `dotdot` span, and rustc ADT metadata for struct/union field counts and non-exhaustive field-list status.

## Control Flow
The check ignores expansion spans, then matches struct patterns with an explicit rest pattern. It resolves the pattern type, confirms the ADT is a struct or union, compares bound field count to the full field count, and verifies the field list is not non-exhaustive. It then suggests deleting `..`.

## Dependencies
Uses `clippy_utils` diagnostics and rustc HIR/type APIs. The only lint dependency is `REST_PAT_IN_FULLY_BOUND_STRUCTS` from the parent module.

## Integration Points
Called from `matches/mod.rs` during pattern checking, not just match-expression checking. It applies wherever the lint pass visits relevant patterns.

## Risks
The non-exhaustive field-list check is essential: removing `..` from non-exhaustive external structs can break compatibility. Macro expansions are skipped to avoid bad spans.

## Test/Build Signals
Tests should include local structs, unions, tuple-like exclusions, non-exhaustive field lists, macro-generated patterns, partial field bindings, and all-fields-with-rest cases.
