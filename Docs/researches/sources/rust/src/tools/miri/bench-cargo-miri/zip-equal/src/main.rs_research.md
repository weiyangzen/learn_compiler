# Research: sources/rust/src/tools/miri/bench-cargo-miri/zip-equal/src/main.rs

## Purpose

This benchmark compares two identical byte slices using zipped iterators, reproducing a pattern that can leave fragmented range-map state and stress Tree Borrows garbage collection.

## Important APIs and Data Structures

Important items are `const LENGTH: usize = (1 << 14) - 1`, static slice `LONG`, function `eq`, `slice::iter`, `Iterator::zip`, and `Iterator::all`.

## Control Flow

`main` asserts `eq(LONG, LONG)`. `eq` first compares lengths, then zips the two slices and checks that every byte pair is equal.

## Dependencies

It depends only on standard slice and iterator APIs.

## Integration Points

The benchmark integrates with Miri RangeMap/Tree Borrows performance testing and the cargo-miri benchmark runner.

## Risks

Changing the length or replacing `zip().all()` with a different equality primitive can remove the pathological access pattern. Because both inputs are the same static slice, aliasing behavior is also part of the intended workload.

## Test and Build Signals

Signals are the final assertion passing and successful benchmark completion. Performance should be compared with the same `LENGTH` and Miri flags.
