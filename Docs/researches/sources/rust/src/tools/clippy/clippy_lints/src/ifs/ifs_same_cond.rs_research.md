# Research: sources/rust/src/tools/clippy/clippy_lints/src/ifs/ifs_same_cond.rs

## Purpose
This file implements `IFS_SAME_COND`, finding repeated equivalent conditions in an `if`/`else if` chain when the repeated condition is likely side-effect-free.

## Important APIs/Data Structures
`check` searches condition slices with `search_same`, using `hash_expr` for bucketing and equality predicates based on `eq_expr_value` or `SpanlessEq`. `method_caller_is_mutable` determines whether method-call receivers may have mutable or interior-mutable effects.

## Control Flow
For each candidate group of same-hash conditions, the equality predicate rejects method-call conditions if the receiver is mutable, interior mutable, or not a simple immutable binding. Otherwise it compares conditions structurally/value-wise. Repeated groups are emitted as one diagnostic spanning all repeated condition expressions.

## Dependencies
The implementation depends on `InteriorMut`, type checking, local binding lookup, expression hashing/equality, and Clippy search utilities.

## Integration Points
`ifs/mod.rs` passes the shared `InteriorMut` cache configured from Clippy settings. `same_functions_in_if_cond` separately handles cases with repeated function calls that this lint avoids.

## Risks
Side-effect filtering is conservative but not complete. Method calls on immutable receivers can still have side effects outside the tracked interior-mutability cases. Hash/equality changes in Clippy utilities can affect grouping behavior.

## Test/Build Signals
Tests should cover repeated pure expressions, repeated function calls, mutable receiver methods, interior-mutable receiver methods, immutable binding receivers, and multiple repeated-condition groups in one chain.
