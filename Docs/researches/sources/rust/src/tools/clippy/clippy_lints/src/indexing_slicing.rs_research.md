# Research: sources/rust/src/tools/clippy/clippy_lints/src/indexing_slicing.rs

## Purpose
This file implements `INDEXING_SLICING` and `OUT_OF_BOUNDS_INDEXING`, warning on indexing/slicing operations that may panic and separately reporting constant out-of-bounds array access.

## Important APIs/Data Structures
`IndexingSlicing` stores `allow_indexing_slicing_in_tests` and `suppress_restriction_lint_in_const`. `to_const_range` evaluates range bounds for arrays. `ty_has_applicable_get_function` determines whether an ADT has an inherent `get` method compatible with the indexing operation.

## Control Flow
`check_expr` matches index expressions, filters const contexts per config, checks whether the receiver is slice/array-like or has an applicable `get`, and skips proc macros. Range indices on arrays are evaluated when possible; constant out-of-bounds starts or ends emit `OUT_OF_BOUNDS_INDEXING`, fully constant in-bounds ranges return early, and dynamic ranges emit `INDEXING_SLICING` unless allowed in tests. Non-range indices similarly detect constant out-of-bounds array indices and otherwise warn about possible panic.

## Dependencies
The module depends on HIR range helpers, constant evaluation, type deref chains, array length evaluation, diagnostic item lookup for `Option`, inherent method lookup, test detection, and const-context detection.

## Integration Points
This standalone restriction/correctness pass is controlled by Clippy config for tests and const contexts. It intentionally excludes string slicing, which another lint covers.

## Risks
The compatible-`get` heuristic for ADTs is approximate around type parameters/projections. Constant evaluation returns early to leave some cases to rustc const diagnostics. The restriction lint can be noisy in intentionally panicking code, hence test and const suppression config.

## Test/Build Signals
Tests should cover arrays, slices, vectors, custom ADTs with `get`, ranges of all forms, inclusive ranges, constant in-bounds/out-of-bounds indices, const blocks, tests with allow config, proc macros, and string slices being excluded.
