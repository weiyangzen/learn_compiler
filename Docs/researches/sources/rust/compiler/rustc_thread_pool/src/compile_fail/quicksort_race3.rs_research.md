# Research: sources/rust/compiler/rustc_thread_pool/src/compile_fail/quicksort_race3.rs

## Purpose
Provides a compile-fail doctest proving `join` cannot run two closures that both mutably borrow the same upper slice from a partition.

## Important APIs/Data Structures
The doctest defines quicksort helpers, splits a mutable slice into `(_lo, hi)`, and attempts to call `rustc_thread_pool::join(|| quick_sort(hi), || quick_sort(hi))`.

## Control Flow
The snippet reaches the invalid `join` call after partitioning. Both closures would need unique mutable access to `hi`, so compilation fails.

## Dependencies
Depends on Rust borrow checking and `join`'s closure capture behavior. The expected error is `E0524`.

## Integration Points
Included in `compile_fail/mod.rs` as part of the crate's doctest soundness suite for parallel mutable operations.

## Risks
The specific error code may change. If the snippet ever compiled, it would indicate a serious aliasing regression for safe parallel APIs.

## Test/Build Signals
Doctest success means the compiler rejects duplicate mutable capture of `hi` in parallel closures.
