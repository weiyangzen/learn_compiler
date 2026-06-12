# Research: sources/rust/library/test/src/helpers/shuffle.rs

## Purpose
Implements deterministic test shuffling and shuffle-seed selection.

## Important APIs/data structures
`get_shuffle_seed` returns the explicit seed or a time-derived seed when shuffling is enabled. `shuffle_tests` hashes test names and uses an internal `Rng` to permute `(TestId, TestDescAndFn)` slices.

## Control flow
The RNG state is repeatedly rehashed with an `extra` hash of the test-name set. A simple in-place shuffle swaps the first element of each remaining suffix with a pseudo-random index.

## Dependencies
Depends on `DefaultHasher`, system time, `TestOpts`, `TestDescAndFn`, `TestId`, and `TestName`.

## Integration points
`lib.rs::run_tests` calls this after filtering and before scheduling tests.

## Risks
The modulo operation can introduce bias. Order depends on both seed and test-name hash, so identical seeds across different test sets intentionally produce different orders.

## Test/build signals
`src/tests.rs` includes shuffle determinism, seed, and name-set dependency tests.
