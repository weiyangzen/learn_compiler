# Research: sources/rust/library/portable-simd/crates/core_simd/tests/pointers.rs

## Purpose
Property-tests SIMD pointer-lane methods against scalar raw pointer methods for const and mutable pointers.

## Important APIs/Data Structures
Defines `common_tests!` for `*const u32` and `*mut u32` vectors. It covers `is_null`, `addr`, `with_addr`, `expose_provenance`, `wrapping_offset`, `wrapping_add`, and `wrapping_sub`. Const-pointer-specific tests cover `cast_mut` and `core::ptr::with_exposed_provenance`; mutable-pointer-specific tests cover `cast_const` and `core::ptr::with_exposed_provenance_mut`.

## Control Flow
Each generated test uses `test_helpers` elementwise comparison helpers to feed arrays of generated pointer values into the SIMD method and scalar method, then compares lane-wise results.

## Dependencies
Depends on `core_simd::simd::{Simd, ptr::{SimdConstPtr, SimdMutPtr}}`, portable SIMD, and `test_helpers` strategies for pointer values.

## Integration Points
Validates the pointer extension traits used by gather/scatter implementations and by user code doing SIMD pointer arithmetic or provenance-preserving transformations.

## Risks
Pointer provenance APIs are subtle and evolving. The tests compare values and exposed addresses but do not dereference generated pointers, so they avoid memory unsafety while still checking arithmetic and conversion behavior. Backend or language changes around strict provenance can affect expected behavior.

## Test/Build Signals
Passing means SIMD pointer helpers match scalar raw pointer methods for generated pointer values across the lane matrix.
