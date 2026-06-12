# Research: sources/rust/src/tools/clippy/clippy_lints/src/missing_asserts_for_indexing.rs

## Purpose
Implements `MISSING_ASSERTS_FOR_INDEXING`, warning when a slice is indexed multiple times without a preceding length assertion covering the highest index.

## Important APIs/Data Structures
`LengthComparison` models normalized length comparisons. `IndexEntry` records stray asserts, asserts paired with indexes, and indexes without asserts. `UnindexMap<u64, Vec<IndexEntry>>` groups entries by `hash_expr` while `eq_expr_value` disambiguates collisions.

## Control Flow
`check_body` walks expressions without descending closures. `check_index` records slice indexing with literal or literal range upper bounds. `check_assert` recognizes assert-like length checks, including expanded `assert!`, `assert_eq!`, and `assert_ne!`. `report_indexes` emits when multiple indexes exist and either no assert or an insufficient/asserted-wrong bound is found.

## Dependencies
Uses Clippy comparison normalization, macro helpers, higher-level HIR range/if extraction, source snippets, expression hashing/equality, rustc literal kinds, HIR type checking, and diagnostics.

## Integration Points
Registered as `MissingAssertsForIndexing` late pass and runs per HIR body.

## Risks
Optimizer behavior is hard to predict; the lint is conservative but still prone to false positives. It only understands local assertions in the same body and literal indexes/ranges. Ordering checks use source span positions.

## Test/Build Signals
Tests should cover repeated indexing, first index already highest, ranges, inclusive ranges, asserts before/after indexing, insufficient asserts, `assert_eq!`/`debug_assert_eq!`, closures, non-slice indexing, and expression-equivalent slice references.
