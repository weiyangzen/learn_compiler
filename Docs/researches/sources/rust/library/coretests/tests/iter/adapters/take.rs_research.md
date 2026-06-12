# Research: sources/rust/library/coretests/tests/iter/adapters/take.rs

## Purpose
This file tests `Iterator::take`, which limits an iterator to a fixed number of items. It covers direct consumption, `nth`, `nth_back`, `advance_by`, short inputs, try-folds, by-reference consumption, exact-size repeat iterators, and reverse zip behavior.

## Important APIs/Data Structures
The tests use `take`, `nth`, `nth_back`, `advance_by`, `try_fold`, `try_rfold`, `by_ref`, `repeat`, `repeat_with`, `zip`, `rev`, and `NonZero`.

## Control Flow
Tests take different limits from ranges, arrays, repeated sources, and zipped iterators. They verify output, residual iterator state, exact size accounting, and reverse interactions after limiting.

## Dependencies
The file depends on `core::iter::*`, `core::num::NonZero`, and unstable advance-by behavior.

## Integration Points
It is included by `iter/adapters/mod.rs` and tests a widely used adapter that composes with nearly every iterator source.

## Risks
Risks include consuming more than the limit, leaving the underlying iterator in the wrong state, incorrect reverse behavior, bad exact-size metadata, and fold paths bypassing the limit.

## Test/Build Signals
Passing tests signal that `take` enforces limits consistently across direct, reverse, and optimized iterator operations.
