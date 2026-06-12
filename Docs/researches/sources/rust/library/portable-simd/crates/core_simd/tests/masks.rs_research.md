# Research: sources/rust/library/portable-simd/crates/core_simd/tests/masks.rs

## Purpose
Tests the public `Mask` API across supported mask element types, including lane mutation, queries, conversions, casting, bitmask conversion, and first-set discovery.

## Important APIs/Data Structures
Defines `test_mask_api!`, which generates modules for `i8`, `i16`, `i32`, `i64`, and `isize`. It uses `Mask::<T, N>::splat`, `set`, `test`, `any`, `all`, `from_array`, `to_array`, `to_simd`, `from_simd`, `to_bitmask`, `from_bitmask`, `cast`, `Into<Mask<_>>`, and `first_set`.

## Control Flow
For each mask element type, generated tests mutate known boolean arrays lane-by-lane, assert panics for invalid lane indices, validate aggregate predicates, round-trip through integer masks and compact bitmasks, cast between mask element widths, and compare `first_set` against scalar trailing-zero logic for every `u8` bit pattern.

## Dependencies
Depends on `core_simd::simd::Mask`, the `MaskElement` trait for cast testing, portable SIMD, and optional wasm browser test support.

## Integration Points
Covers the primary user-facing mask type that `Simd` comparisons, selection, masked memory operations, and boolean mask aliases depend on.

## Risks
Bitmask ordering and all-ones integer representation are compatibility-sensitive. Invalid lane checks must remain panicking. Cast coverage assumes all listed mask element conversions preserve boolean lane values.

## Test/Build Signals
Passing indicates the generic `Mask` API behaves consistently across mask integer widths and preserves values through array, integer SIMD, bitmask, and cast conversions.
