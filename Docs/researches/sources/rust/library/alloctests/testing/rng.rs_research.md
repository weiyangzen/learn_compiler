# Research: sources/rust/library/alloctests/testing/rng.rs

## Purpose
Supplies a tiny deterministic XorShift RNG for tests needing repeatable pseudo-random unique numbers without pulling in a full RNG abstraction.

## Important APIs/Data Structures
`DeterministicRng` stores `count`, `x`, `y`, `z`, and `w`. `new` initializes fixed seeds. `next` advances the xorshift state and returns a `u32`, asserting that no more than 70029 values are requested.

## Control Flow
Callers construct the RNG once, then call `next` repeatedly. Each call shifts the state registers, computes the next xorshift value, increments the count, and asserts the uniqueness guarantee's supported bound.

## Dependencies
The file has no external imports. It uses integer shifts, xor, and an assertion.

## Integration Points
Available as `crate::testing::rng::DeterministicRng` for randomized but reproducible collection tests in `alloctests`.

## Risks
The uniqueness guarantee is bounded and enforced by panic after 70029 calls. The generator is not cryptographic and should only be used for deterministic test data. Changing seeds can invalidate expected orders in tests.

## Test/Build Signals
Downstream tests rely on stable sequences and assertion-free generation. Build signal is minimal because the file is self-contained.
