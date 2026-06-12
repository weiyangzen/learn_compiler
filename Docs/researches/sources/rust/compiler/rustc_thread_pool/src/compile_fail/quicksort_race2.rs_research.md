# Research: sources/rust/compiler/rustc_thread_pool/src/compile_fail/quicksort_race2.rs

## Purpose
Provides a compile-fail doctest proving `join` cannot simultaneously borrow a partitioned subslice and the original mutable slice.

## Important APIs/Data Structures
The snippet defines quicksort helpers and calls `rustc_thread_pool::join(|| quick_sort(lo), || quick_sort(v))` after `let (lo, _hi) = v.split_at_mut(mid)`.

## Control Flow
After partitioning, the first closure captures `lo` and the second captures `v`. The borrow checker rejects using the original mutable slice while a split mutable borrow is still active.

## Dependencies
Depends on Rust's mutable aliasing rules and `join` closure typing. The expected compile error is `E0500`.

## Integration Points
Run via the crate's compile-fail doctest module. It documents and tests how safe slice splitting must be used with parallel joins.

## Risks
Diagnostic code changes can require doctest maintenance. Weakening this check would allow overlapping mutation across parallel closures.

## Test/Build Signals
The doctest should fail with `E0500`. Passing rustdoc compile-fail execution confirms this misuse remains rejected.
