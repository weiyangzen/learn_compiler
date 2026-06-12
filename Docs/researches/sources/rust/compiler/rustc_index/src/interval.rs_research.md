# Research: sources/rust/compiler/rustc_index/src/interval.rs

## Purpose

This file implements interval-based sets and sparse interval matrices for typed indices. It optimizes cases where present elements form contiguous or highly compressible ranges.

## Important APIs/Data Structures

`IntervalSet<I>` stores sorted, non-adjacent inclusive `(u32, u32)` intervals in `SmallVec`. Public operations include `insert`, `insert_range`, `append`, `append_range`, `contains`, `superset`, `disjoint`, `first_unset_in`, `last_set_in`, `insert_all`, and `union`. `SparseIntervalMatrix<R, C>` stores `IndexVec<R, IntervalSet<C>>` rows.

## Control Flow

Range bounds are converted to inclusive `u32` endpoints. `insert_range` uses `partition_point` to find overlapping or adjacent intervals, then extends, merges, drains, or inserts. Append variants assume monotonic inputs and only inspect the last interval. Matrix operations lazily ensure rows before mutating them.

## Dependencies

The file depends on nightly `std::iter::Step`, `smallvec::SmallVec`, `Idx`, and `IndexVec`.

## Integration Points

The interval module is exported only with the `nightly` feature. It complements bit matrices for contiguous reachability or constraint sets and uses typed indices consistently with the rest of `rustc_index`.

## Risks

Intervals are stored as `u32`, so domains must fit that representation. Invariants require intervals to be sorted, valid, and non-adjacent. Append methods assert monotonic use and can misbehave if callers violate ordering assumptions.

## Test/Build Signals

The companion tests cover range insertion/merging, containment, adjacent interval collapse, and last-set queries against simple reference implementations.
