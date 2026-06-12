# Research: sources/rust/compiler/rustc_thread_pool/src/compile_fail/quicksort_race1.rs

## Purpose
Provides a compile-fail doctest proving `join` cannot run two closures that mutably borrow the same lower slice from a quicksort partition.

## Important APIs/Data Structures
The snippet defines `quick_sort<T: PartialOrd + Send>`, `partition`, and calls `rustc_thread_pool::join`. It splits a mutable slice into `(lo, _hi)` and tries to pass `lo` to both closures.

## Control Flow
The example partitions a slice, derives `lo`, then attempts `join(|| quick_sort(lo), || quick_sort(lo))`. Compilation should fail before runtime because two closures would require overlapping mutable access.

## Dependencies
Depends on Rust borrow checking and `join`'s closure bounds. The expected error is `E0524`, capturing two closures requiring unique access.

## Integration Points
Included through `compile_fail/mod.rs` and run as a doctest. It protects the safety contract of fork-join parallelism over mutable slices.

## Risks
The test is tied to a specific diagnostic code. If borrow-checker diagnostics change, the doctest may need updating while retaining the same semantic check.

## Test/Build Signals
Doctest success means the snippet fails to compile with the expected unique-borrow error. If it compiles, `join` or borrow checking would be unsound for this pattern.
