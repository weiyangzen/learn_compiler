# Research: sources/rust/src/tools/clippy/clippy_lints/src/iter_over_hash_type.rs

## Purpose
This file implements `ITER_OVER_HASH_TYPE`, a restriction lint that reports `for` loops over unordered hash-based collections and their iterator types. The lint targets codebases where nondeterministic iteration order is undesirable.

## Important APIs/Data Structures
The pass is `IterOverHashType`. It uses `clippy_utils::higher::ForLoop` to recognize lowered `for` loops and a local array of diagnostic symbols for `HashMap`, `HashSet`, and common map/set iterator types.

## Control Flow
`check_expr` attempts to parse each expression as a `ForLoop`. For matching loops, it ignores macro-expanded loop bodies, obtains the loop argument type, peels references, and compares the type against the diagnostic-item symbol list. If any symbol matches, it emits a span lint on the loop expression.

## Dependencies
Dependencies are limited to HIR expression traversal, type checking results for the loop argument, Clippy's higher-level `ForLoop` extractor, diagnostic item matching through `MaybeDef`, and Clippy diagnostics.

## Integration Points
`lib.rs` declares `mod iter_over_hash_type;` and registers `IterOverHashType` as a late lint pass. It is standalone and has no configuration.

## Risks
The lint is intentionally restrictive and may flag valid code where nondeterministic order is acceptable. Coverage depends on rustc diagnostic names for hash collection and iterator types. It does not inspect custom hash-like containers.

## Test/Build Signals
Tests should cover direct `HashMap`/`HashSet` consumption, borrowed collections, keys/values/iter/drain iterators, macro expansion suppression, and ordered alternatives that should not lint. Build signals include successful diagnostic-symbol resolution for standard collection types.
