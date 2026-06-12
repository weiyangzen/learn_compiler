# Research: sources/rust/library/portable-simd/crates/core_simd/src/simd/ptr/mut_ptr.rs

## Purpose
This file implements SIMD operations for vectors of mutable raw pointers.

## Important APIs/Data Structures
`SimdMutPtr` is a sealed trait with associated types for same-lane `usize`, `isize`, mutable cast pointer vectors, const pointer vectors, and masks. It is implemented for `Simd<*mut T, N>`.

## Control Flow
`is_null` compares against a null mutable pointer splat. `cast` and `cast_const` use `simd_cast_ptr` with thin-pointer metadata assertions. `addr` and `without_provenance` transmute between pointer and address vectors. `with_addr` reconstructs pointers with the original provenance through byte-pointer wrapping offsets. Provenance-exposing and wrapping-offset methods call SIMD pointer intrinsics.

## Dependencies
It depends on `Simd`, `Mask`, `SimdPartialEq`, `SimdUint`, `core::ptr::Pointee`, pointer/provenance intrinsics, and transmute support.

## Integration Points
The trait is re-exported in `simd::ptr` and the prelude. Pointer equality and ordering use the address APIs, and const/mut pointer conversions connect this file to `const_ptr.rs`.

## Risks
The same provenance caveats as const pointers apply, with the additional risk that mutable pointers may later be used for writes outside this API. No dereference is performed here, but address construction methods can produce pointers that are invalid for non-zero-sized memory access.

## Test/Build Signals
Pointer method tests, Miri runs, and comparison tests over mutable pointer vectors are the strongest validation signals.
