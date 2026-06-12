# Research: sources/rust-clippy/clippy_lints/src/missing_asserts_for_indexing.rs

## Purpose
Implements `MISSING_ASSERTS_FOR_INDEXING`, a restriction lint that detects repeated indexing into the same slice where a preceding assertion does not establish a length large enough for the highest index. The goal is to enable bounds-check elimination and make assumptions explicit.

## Important APIs/Data Structures
Key structures are `LengthComparison`, representing normalized forms of length comparisons, and `IndexEntry`, representing stray asserts, asserted indexing, or indexing without asserts for a given slice expression. The pass uses `UnindexMap<u64, Vec<IndexEntry>>` keyed by `hash_expr`, with `eq_expr_value` to disambiguate hash buckets.

## Control Flow
`check_body` visits expressions without entering closures. `check_index` records slice indexing expressions with literal or range upper bounds. `check_assert` records assert-like expressions that compare `slice.len()` to an integer, including expanded `assert!`, `assert_eq!`, and `assert_ne!` forms. Entries are upgraded when an assert precedes indexes for the same slice. After collection, `report_indexes` reports repeated indexing when the first index was not already the highest and either no assert exists or the assert does not cover the highest observed index.

## Dependencies
The lint relies on Clippy comparison normalization, `higher::If` and `Range`, macro helpers, snippet utilities, expression hashing/equality, and rustc HIR/type checking to identify slices and never-typed assert branches.

## Integration Points
It is registered by `declare_lint_pass!(MissingAssertsForIndexing => [MISSING_ASSERTS_FOR_INDEXING])` and runs per body. It integrates with optimizer-oriented Clippy guidance by suggesting suitable `assert!` or `assert_eq!` forms.

## Risks
The lint has documented false positives because optimizer behavior and slice length knowledge can come from contexts it cannot see. It only tracks asserts in the same body and skips closures. Index extraction only supports integer literals and simple ranges. The ordering logic intentionally avoids cases where the first indexed element is already the highest.

## Test/Build Signals
Tests should cover repeated literal indexing, ranges, correct and incorrect asserts, equality asserts, debug/assert macro variants, reversed comparisons, indexing after assertions, separate slice expressions with same hash bucket, closures, and cases where the first index is highest.
