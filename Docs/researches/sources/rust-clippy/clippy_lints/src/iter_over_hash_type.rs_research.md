# Research: sources/rust-clippy/clippy_lints/src/iter_over_hash_type.rs

## Purpose
`iter_over_hash_type.rs` implements `ITER_OVER_HASH_TYPE`. It warns on `for` loops over unordered hash-based map/set types and their iterator views, for codebases that require deterministic iteration.

## Important APIs/data structures
The stateless `IterOverHashType` pass uses `higher::ForLoop` to recognize desugared for loops. It compares the loop argument type against diagnostic symbols for `HashMap`, `HashSet`, and their iterator/drain/key/value types.

## Control flow
`check_expr` detects a for loop, skips expanded loop bodies, peels references from the loop argument type, and emits if the type is one of the known hash collection or hash iterator diagnostic items.

## Dependencies
The lint depends on HIR for-loop recognition, type checking results, diagnostic item symbols for standard hash types, and diagnostic helpers.

## Integration points
`lib.rs` registers it as a late pass. It is a restriction lint and only targets recognized standard-library hash types, not arbitrary unordered custom collections.

## Risks
The known-type list may need updates when standard hash iterator internals change. It does not inspect semantic ordering guarantees beyond diagnostic type identity.

## Test/build signals
Tests should cover owned maps/sets, borrowed iterators, keys/values/drain iterators, non-hash ordered maps, macro-expanded loops, and reference peeling. Build signals include diagnostic item symbol changes for collection iterator types.
