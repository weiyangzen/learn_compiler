# Research: sources/rust-clippy/clippy_lints/src/indexing_slicing.rs

## Purpose
`indexing_slicing.rs` implements `INDEXING_SLICING` and `OUT_OF_BOUNDS_INDEXING`. It warns about potentially panicking indexing/slicing and separately reports constant out-of-bounds array indexes or ranges as correctness issues.

## Important APIs/data structures
`IndexingSlicing` carries `allow_indexing_slicing_in_tests` and `suppress_restriction_lint_in_const`. Helpers include `to_const_range` for range bounds and `ty_has_applicable_get_function` for ADTs whose inherent `get` returns a compatible `Option`.

## Control flow
`check_expr` processes `ExprKind::Index` only. It verifies that the indexed type is a slice, array, or ADT with a suitable `get` method through the deref chain, and skips proc-macro code. Range indexes get constant-range analysis for arrays: known out-of-bounds bounds trigger `OUT_OF_BOUNDS_INDEXING`, fully constant in-bounds ranges return without restriction lint, and other ranges get `.get` help unless tests are allowed. Non-range indexes similarly constant-evaluate array indexes, reporting out-of-bounds and otherwise letting rustc handle constant cases, then emits the restriction lint for runtime indexes.

## Dependencies
The lint depends on const evaluation, `higher::Range`, type layout and method lookup helpers, HIR const-context queries, diagnostic helpers, and test/proc-macro filters.

## Integration points
`lib.rs` registers `IndexingSlicing::new(conf)` as a late pass. It coordinates with rustc constant indexing diagnostics and with Clippy's string slicing lint by avoiding string-specific handling here.

## Risks
`ty_has_applicable_get_function` is heuristic for ADTs and may accept generic/projection cases imprecisely. Const-block indexes are skipped. Suggestions in const contexts may not compile, so diagnostics add a note.

## Test/build signals
Tests should cover arrays, slices, custom `get` ADTs, ranges with open/closed limits, constant in-bounds and out-of-bounds cases, tests configuration, const contexts, and macro exclusions. Build risks include HIR index/range and method lookup API changes.
