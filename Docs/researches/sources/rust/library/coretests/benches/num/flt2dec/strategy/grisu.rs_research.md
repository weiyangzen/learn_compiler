# Research: sources/rust/library/coretests/benches/num/flt2dec/strategy/grisu.rs

## Purpose

Benchmarks the grisu float-to-decimal strategy directly, including edge cases for exact formatting.

## Important APIs and Data Structures

Important APIs are `decode_finite`, `format_shortest`, `format_exact`, `MaybeUninit` buffers, `Decoded`, `FullDecoded`, and `MAX_SIG_DIGITS`.

## Control Flow

The helper decodes a finite float and panics on non-finite results. Benchmarks format small, max, one, trailing-zero, and halfway-point values with shortest or exact modes and several buffer sizes.

## Dependencies

Depends on `core::num::imp::flt2dec::strategy::grisu::*`, `std::mem::MaybeUninit`, and parent flt2dec imports through `super::super::*`.

## Integration Points

Loaded as `flt2dec::strategy::grisu`, next to the dragon strategy benchmarks. It provides direct performance signals for the grisu backend.

## Risks

The file duplicates a `decode_finite` helper, so drift from the parent helper is possible. It also relies on private internal APIs and hard-coded floating literals for edge behavior.

## Test and Build Signals

Build signal is successful access to grisu internals. Runtime signal is benchmark output across shortest, exact, trailing-zero, and halfway-point cases.
