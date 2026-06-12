# Research: sources/rust/library/core/src/array/equality.rs

## Purpose

`array/equality.rs` implements equality relationships for fixed-size arrays and related slice references. It provides the stable `PartialEq` and `Eq` behavior for `[T; N]`, including comparisons against `[U; N]`, `[U]`, `&[U]`, `&mut [U]`, and the reverse borrowed-slice forms. It also centralizes the specialization hook that lets bytewise-comparable element types compare whole arrays through a raw memory equality check.

## Important APIs and Data Structures

- `impl<T, U, const N: usize> const PartialEq<[U; N]> for [T; N]` delegates array-to-array `eq` and `ne` through `SpecArrayEq`.
- Slice/array cross-impls compare only when the slice can be viewed as an array of length `N` through `as_array::<N>()`.
- Reference impls for `&[T]`, `&mut [T]`, `&[U]`, and `&mut [U]` forward to the slice/array implementations and intentionally omit some lower-value impls to reduce code size.
- `impl<T: Eq, const N: usize> Eq for [T; N]` marks arrays as `Eq` when their elements are `Eq`.
- `const trait SpecArrayEq<Other, const N: usize>` supplies `spec_eq` and `spec_ne`.
- The default `SpecArrayEq` impl compares arrays by slicing them, while the `BytewiseEq` specialization calls `crate::intrinsics::raw_eq`.

## Control Flow

For `[T; N] == [U; N]`, the public `PartialEq` impl calls `SpecArrayEq::spec_eq`. The default specialization turns both arrays into slices and uses slice equality, preserving element-by-element semantics. If `T: BytewiseEq<U>`, the specialized impl compares the entire array representation with `raw_eq`, and `spec_ne` negates that result.

For `[T; N] == [U]` or `[T] == [U; N]`, the slice side is first converted with `as_array::<N>()`. A successful conversion reuses array equality; a length mismatch returns `false` for `eq` and `true` for `ne`. Borrowed slice impls dereference to these core paths.

## Dependencies

The file depends on `crate::cmp::BytewiseEq` for specialization eligibility, `crate::intrinsics::raw_eq` for optimized raw memory comparison, and `crate::mem::transmute` to adapt the right-hand array reference type for raw equality. It also depends on slice methods such as `as_array` and on the compiler's unstable const trait machinery for `const PartialEq` and specialization.

## Integration Points

This file is included by `array/mod.rs` and supplies the equality behavior used by the array primitive. Its implementations must remain coherent with slice equality, slice-to-array conversion, `Eq` derivation for arrays, and bytewise equality specialization elsewhere in `core::cmp`.

## Risks

The `raw_eq` specialization is sound only because arrays have no padding between elements and the element type pair is certified by `BytewiseEq`. Any relaxation of that bound would risk comparing padding, invalid representations, or semantically unequal byte patterns. The cross-slice impls also depend on exact length checks; bypassing `as_array` would risk incorrect equality with slices of different lengths. Because these impls participate in const comparison and specialization, small signature changes can affect trait coherence and const-stability behavior.

## Test and Build Signals

Useful signals include core library builds with `const_cmp`, tests comparing arrays of equal and unequal lengths against slices and mutable slices, tests for zero-length arrays, and tests for bytewise element types where equality should use the optimized path without changing semantics. Compile-time trait checks for `Eq`, `PartialEq` across heterogeneous element types, and const-evaluable comparisons are also important.
