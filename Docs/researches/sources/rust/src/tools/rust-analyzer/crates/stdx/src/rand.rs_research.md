# Research: sources/rust/src/tools/rust-analyzer/crates/stdx/src/rand.rs

## Purpose
This file provides tiny random utilities without depending on the full `rand` crate.

## Important APIs and Data Structures
`shuffle<T>` implements in-place shuffling using a caller-provided random-index function. `seed` produces a u64 seed from `RandomState`.

## Control Flow
`shuffle` walks backward from the last element, asks for a random index within the current bound, swaps, and continues until one element remains. `seed` creates a randomized hash builder and returns a hasher finish value.

## Dependencies
It uses only standard hashing and collections random state.

## Integration Points
Callers can pair `seed` with a lightweight PRNG and pass a bounded index callback to `shuffle`.

## Risks
`shuffle` assumes the slice is non-empty; `slice.len() - 1` underflows for empty slices. The random-index callback must return a valid index for the current bound, or `swap` panics.

## Test/Build Signals
There are no local tests. Boundary tests should cover empty slices if the API is hardened, single-element slices, and deterministic callbacks.
