# Research: sources/rust/compiler/rustc_index/src/interval/tests.rs

## Purpose

This file tests `IntervalSet` insertion, merging, containment, and lookup behavior, especially around adjacent ranges and empty ranges.

## Important APIs/Data Structures

Tests use `IntervalSet::<u32>` and `IntervalSet::<usize>` with `insert`, `insert_range`, `contains`, `iter`, `iter_intervals`, and `last_set_in`. The private `map` field is checked in some cases through module-local visibility.

## Control Flow

Each test creates a fresh interval set, inserts points or ranges in orders that should overlap, extend, merge, or no-op, and compares iteration output to expected contiguous sequences. The `last_set_in` test compares the optimized method with a simple scan over `iter()`.

## Dependencies

The file imports `super::*`, relying on private access through the `#[cfg(test)]` module in `interval.rs`. It also depends on standard range-bound behavior for exclusive and inclusive ranges.

## Integration Points

These tests validate the nightly-only interval module exported from `rustc_index::interval`. They protect callers that rely on compact, ordered interval representation rather than dense bit vectors.

## Risks

The test suite focuses on `IntervalSet` and does not directly test `SparseIntervalMatrix`. Because it compares exact intervals in some cases, representation-preserving behavior is constrained.

## Test/Build Signals

Passing tests signal correct collapse of adjacent intervals, correct idempotent insertion, correct exclusive/inclusive range handling, and agreement between `last_set_in` and a straightforward scan.
