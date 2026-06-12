# Research: sources/rust/library/portable-simd/crates/core_simd/src/vector.rs

## Purpose
Defines the core `Simd<T, const N: usize>` vector type for portable SIMD, including safe array/slice conversions, masked contiguous loads and stores, gather/scatter helpers, pointer gather/scatter entry points, and trait implementations that make vectors behave like fixed-size arrays for comparison, hashing, and conversion.

## Important APIs/Data Structures
Key items are `#[repr(simd, packed)] pub struct Simd<T, N>([T; N])`, the unsafe sealed marker trait `SimdElement`, and the mask association `type Mask: MaskElement`. Public methods include `LEN`, `len`, `splat`, `as_array`, `as_mut_array`, `from_array`, `to_array`, `from_slice`, `copy_to_slice`, `load_or_default`, `load_or`, `load_select_or_default`, `load_select`, `load_select_unchecked`, `load_select_ptr`, `gather_or`, `gather_or_default`, `gather_select`, `gather_select_unchecked`, `gather_ptr`, `gather_select_ptr`, `store_select`, `store_select_unchecked`, `store_select_ptr`, `scatter`, `scatter_select`, `scatter_select_unchecked`, `scatter_ptr`, and `scatter_select_ptr`. The private helpers `lane_indices` and `mask_up_to` generate lane masks for bounds-safe partial memory operations.

## Control Flow
Construction flows through `splat` or array/slice loaders. `from_array` and `to_array` use private `load` and `store` helpers backed by `MaybeUninit` and `copy_nonoverlapping` to avoid reading padding in non-power-of-two SIMD layouts. Safe masked load/store APIs first intersect caller masks with `mask_up_to(slice.len())`, then call pointer-level intrinsics. Gather/scatter APIs similarly derive masks from index comparisons before delegating to unchecked or pointer-level routines. Trait impls convert through arrays for lexicographic ordering and use SIMD equality intrinsics plus `Mask::all`/`Mask::any` for equality.

## Dependencies
Uses `core::intrinsics::simd` intrinsics including splat, masked load/store, gather, and scatter; `SimdAlign::Element`; `Mask` and `MaskElement`; numeric comparison traits such as `SimdPartialOrd` and `SimdUint`; pointer extension traits `SimdConstPtr` and `SimdMutPtr`; and `core::ptr::Pointee` for restricting pointer element implementations to thin pointers.

## Integration Points
This is the central vector storage and memory-access layer consumed by the rest of `core_simd::simd`. Operator, numeric, mask, pointer, swizzle, byte-conversion, and test modules assume `Simd` can round-trip to arrays and can safely suppress disabled or out-of-bounds masked accesses. Public conversion impls (`From<[T; N]>`, `From<Simd<T, N>> for [T; N]`, and `TryFrom<&[T]>`) are the bridge between scalar Rust data and SIMD values.

## Risks
The unsafe boundary is substantial: layout assumptions for `repr(simd, packed)`, padding avoidance, masked pointer accesses, and gather/scatter index masking must stay correct. `scatter_select_unchecked` is especially sensitive to aliasing and borrow invalidation because it derives raw mutable pointers from `&mut [T]`. Integer arithmetic is intentionally wrapping except for divide/rem zero behavior, so callers expecting debug overflow checks can be surprised. Any future change to SIMD lane limits, mask representation, pointer metadata support, or intrinsic contracts can invalidate safety comments.

## Test/Build Signals
Coverage is distributed across the portable-simd tests in this work item: layout tests verify size parity with arrays, load/store tests check out-of-bounds mask suppression, cast and ops tests exercise conversions and arithmetic across lane counts, pointer tests validate pointer element operations, and Miri-specific lane throttling in `test_helpers` reduces intrinsic coverage cost. Build requires nightly portable SIMD support and currently uses the crate's nightly toolchain configuration.
