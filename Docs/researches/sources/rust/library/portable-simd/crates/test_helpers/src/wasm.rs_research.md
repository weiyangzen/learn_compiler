# Research: sources/rust/library/portable-simd/crates/test_helpers/src/wasm.rs

## Purpose
Provides proptest strategies for `u128` and `i128` on wasm targets where proptest lacks native 128-bit number strategies.

## Important APIs/Data Structures
The `impl_num!` macro creates `u128` and `i128` modules, each with `Any`, `BinarySearch`, an inner `UniformArrayStrategy<proptest::num::u64::Any, [u64; 2]>`, and public constant `ANY`.

## Control Flow
The strategy generates two `u64` lanes, transmutes the current `[u64; 2]` into the requested 128-bit integer type, and delegates shrinking/complication to the inner array value tree.

## Dependencies
Depends on `test_helpers::array::UniformArrayStrategy`, proptest `Strategy`/`ValueTree`, and unsafe transmutation between `[u64; 2]` and 128-bit integers.

## Integration Points
Used by `DefaultStrategy for u128/i128` in `test_helpers::lib` when compiling for wasm32.

## Risks
The transmute assumes the target representation of 128-bit integers is compatible with two `u64` words for test-data generation. It is suitable for generating arbitrary bit patterns but not for a portable serialized byte order contract.

## Test/Build Signals
Successful wasm test compilation and property generation for 128-bit values confirms these fallback strategies are usable. Failures would appear in wasm-only tests that require `u128` or `i128` generation.
