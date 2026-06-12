# Research: sources/rust/library/stdarch/crates/core_arch/src/macros.rs

## Purpose

This file centralizes utility macros and const helpers used by architecture intrinsic implementations. It supplies compile-time assertion macros, a macro for defining public SIMD register wrapper types, convenience wrappers around SIMD intrinsics, and reusable masks/macros for interleaved and deinterleaved vector memory operations.

## Important APIs/Data Structures

- Compile-time assertions:
  - `static_assert!`
  - `static_assert_range!`
  - `static_assert_uimm_bits!`
  - `static_assert_simm_bits!`
- `types!`: generates public `#[repr(simd)]` wrapper structs with stability attributes, `Copy`, `Clone`, `Debug`, `splat`, `as_array`, `as_mut_array`, and conversions to/from `crate::core_arch::simd::Simd`.
- `SimdShuffleIdx<const LEN: usize>`: crate-private `#[repr(simd)]` shuffle index wrapper used by `simd_shuffle!`.
- SIMD operation macros:
  - `simd_shuffle!`
  - `simd_insert!`
  - `simd_extract!`
  - `simd_masked_load!`
  - `simd_masked_store!`
- Const mask builders:
  - `identity`
  - `even`
  - `odd`
  - `deinterleave_mask`
  - `interleave_mask`
- Memory-layout macros:
  - `deinterleaving_load!`
  - `interleaving_store!`

## Control Flow

Most logic runs at compile time through macro expansion or const functions. The assertion macros expand to `const { assert!(...) }`, producing compile-time diagnostics for invalid immediates or ranges.

The `types!` macro has a staging arm that applies a leading stability attribute to every type, then a generation arm that emits the full wrapper type and impl set.

The mask builders use simple const `while` loops to construct index arrays. `deinterleaving_load!` and `interleaving_store!` produce straight-line load, shuffle, transmute, copy, or store code specialized by element type, lane count, and interleave factor. The 3-way cases use `MaybeUninit` or element-wise copies to avoid out-of-bounds reads/writes caused by `repr(simd)` power-of-two padding.

## Dependencies

- Depends on `crate::intrinsics::simd` for shuffle, insert, extract, masked load/store, and splat operations.
- Depends on `crate::core_arch::simd::Simd` for generic vector types.
- Depends on `crate::mem::{transmute, MaybeUninit}` and `crate::ptr` inside generated code.
- `types!` depends on `crate::fmt`, `crate::convert`, and `crate::core_arch::simd::debug_simd_finish`.

## Integration Points

- `loongarch64/lsx/types.rs` uses `types!` to define `m128i`, `m128`, and `m128d`.
- `loongarch64/mod.rs`, `loongarch64/simd.rs`, and `loongarch_shared/mod.rs` use the immediate assertion macros for const-generic instruction operands.
- Architecture modules can use the shuffle/insert/extract and interleave/deinterleave helpers to implement vector load/store and lane-rearrangement intrinsics consistently.
- Generated SIMD wrapper types provide a stable shape for public architecture-specific vector APIs while bridging to internal portable SIMD vectors.

## Risks

- Assertion bounds must match instruction encodings; a wrong bit count can accept invalid code or reject valid code.
- `static_assert_simm_bits!` uses a signed range expression that is intentionally architecture-specific; off-by-one mistakes here would affect many intrinsic wrappers.
- `types!` relies on unsafe pointer casts and transmute compatibility between SIMD wrappers and arrays or `Simd` values.
- Interleaving/deinterleaving macros perform raw pointer reads/writes and copies; callers must provide valid pointers and sufficient memory.
- The padding workaround for 3-way interleaves is important because a direct `repr(simd)` read/write may access beyond the logical element count.

## Test/Build Signals

- Compile-fail tests should validate immediate assertion diagnostics.
- Type layout tests should cover generated SIMD wrappers, array views, and `Simd` conversions.
- Interleave/deinterleave tests should include 2-, 3-, and 4-way cases, with special attention to the 3-way padding path.
- Build errors in downstream architecture modules often point back to macro expansion context, missing imports, or const-evaluation restrictions here.
