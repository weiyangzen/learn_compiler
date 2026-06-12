# Research: sources/rust/library/portable-simd/crates/core_simd/src/simd/ptr/const_ptr.rs

## Purpose
This file implements SIMD operations for vectors of const raw pointers.

## Important APIs/Data Structures
`SimdConstPtr` is a sealed trait with associated types for same-lane `usize`, `isize`, cast pointer vectors, mutable pointer vectors, and masks. It is implemented for `Simd<*const T, N>`.

## Control Flow
`is_null` compares against a null pointer splat. `cast` and `cast_mut` use `simd_cast_ptr` after asserting source and destination pointer metadata are zero-sized. `addr` and `without_provenance` transmute between pointer and address vectors. `with_addr` emulates provenance-preserving address replacement through `u8` pointer offset arithmetic. `expose_provenance` and `with_exposed_provenance` call dedicated SIMD intrinsics. Wrapping offset/add/sub use `simd_arith_offset`.

## Dependencies
It depends on `Simd`, `Mask`, `SimdPartialEq`, `SimdUint`, `core::ptr::Pointee`, pointer and provenance intrinsics, and `core::mem::transmute_copy`.

## Integration Points
Pointer comparison traits call `addr`. User code can manipulate pointer vectors through prelude-imported traits. Mutable pointer APIs mirror this file for mutability conversions.

## Risks
Pointer provenance is subtle. `addr` intentionally discards provenance, `without_provenance` creates no-provenance pointers, and transmute-based implementations are marked as future compiler-intrinsic candidates. Metadata assertions assume current `SimdElement` pointer support is thin-pointer only.

## Test/Build Signals
Tests should cover null checks, casts, address roundtrips, wrapping offsets, provenance APIs where possible, and Miri-sensitive pointer behavior.
