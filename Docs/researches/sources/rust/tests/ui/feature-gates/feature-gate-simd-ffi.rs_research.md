# Research: sources/rust/tests/ui/feature-gates/feature-gate-simd-ffi.rs

## Purpose
This UI test verifies that the `repr_simd` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: LocalSimd; functions: baz, qux, main; attributes: feature(repr_simd), allow(dead_code), repr(simd)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-simd-ffi.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-simd-ffi.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Feature attributes under test or enabled for setup: repr_simd

Representative diagnostic markers: //~ ERROR use of SIMD type
