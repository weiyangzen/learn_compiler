# Research: sources/rust/library/portable-simd/crates/core_simd/src/masks.rs

## Purpose
This file defines SIMD mask types and mask operations, including construction from booleans or integer vectors, lane testing and setting, bitmask conversion, reductions, formatting, comparison, and logical operators.

## Important APIs/Data Structures
`Mask<T, N>` is a `repr(transparent)` wrapper around `Simd<T, N>` where `T: MaskElement`. `MaskElement` is an unsafe sealed trait implemented for signed integer types used as mask lanes. The sealed trait defines mask validity, `TRUE` as all bits set, `FALSE` as zero, unsigned counterpart type, equality, and conversion helpers. `FixEndianness` handles LLVM bitmask endianness conventions.

## Control Flow
Mask construction converts booleans to integer all-ones/zero lanes or validates that incoming integer vectors contain only `0` and `-1`. `to_array` and `from_array` use bool byte representations and SIMD comparisons/casts. `any` and `all` call reduction intrinsics. `to_bitmask` resizes masks to 8/16/32/64 lanes, calls `simd_bitmask`, and fixes endian bit ordering. `from_bitmask` delegates to the `Select` implementation for `u64`. `first_set` either uses trailing zeros on the bitmask or computes the minimum active lane index through vector operations.

## Dependencies
It depends on `Simd`, `SimdCast`, `SimdElement`, `Select`, core intrinsics, `core::mem`, `core::fmt`, and `core::cmp::Ordering`.

## Integration Points
Masks are returned by comparison traits, consumed by `Select`, used by numeric classification APIs, and re-exported through aliases and prelude. Swizzle, comparison, and selection modules preserve mask validity by using `from_simd_unchecked` only when values originate from valid masks or comparison intrinsics.

## Risks
The core invariant is that every mask lane must be either zero or all ones. Unsafe unchecked constructors rely on callers preserving that invariant. Bitmask conversion depends on lane count being at most 64 and on endian correction. `first_set` uses unsafe unchecked assertions after computing an index.

## Test/Build Signals
Mask tests should cover bool array roundtrips, SIMD vector validation, `any`/`all`, bitmask roundtrips, `first_set`, logical operators, formatting, and behavior across big- and little-endian targets.
