# Research: sources/rust/library/stdarch/crates/core_arch/src/wasm32/simd128.rs

## Purpose

This file is the Rust `core_arch` implementation of the WebAssembly `SIMD128` intrinsic surface. It exposes the stable `wasm_simd` API around the Wasm `v128` value type and maps Rust calls to WebAssembly SIMD operations such as loads, stores, lane access, shuffles, swizzles, integer arithmetic, floating-point arithmetic, comparisons, saturating conversions, pairwise extension, dot products, and bitwise selection.

Most public functions are thin `#[target_feature(enable = "simd128")]` wrappers. They reinterpret the opaque `v128` container as a typed portable SIMD vector, call a Rust SIMD intrinsic or LLVM Wasm intrinsic, then convert the result back to `v128`.

## Important APIs/Data Structures

- `pub struct v128(4 x i32)` is the public 128-bit Wasm SIMD value. Its internal representation is arbitrary; semantic lane type is determined by the operation being called.
- The `conversions!` macro adds private `v128::as_*` methods for all lane interpretations used in the file: `u8x16`, `u16x8`, `u32x4`, `u64x2`, `i8x16`, `i16x8`, `i32x4`, `i64x2`, `f32x4`, and `f64x2`. It also adds `const fn v128()` on those SIMD vector types.
- Unsafe LLVM declarations provide Wasm-specific lowering for operations that do not map directly to generic Rust SIMD operations, including swizzle, bitselect, any/all true, bitmask, unsigned average, extended pairwise add, Q15 saturating multiply, dot product, nearbyint, and IEEE min/max.
- Public memory APIs include `v128_load`, `v128_store`, load-extend operations, splat loads, zero loads, and lane load/store functions. Raw pointer APIs are unsafe and intentionally use unaligned reads/writes where Wasm instructions have alignment 1 semantics.
- Constructor and lane APIs include `i8x16`, `u8x16`, `i16x8`, `u16x8`, `i32x4`, `u32x4`, `i64x2`, `u64x2`, `f32x4`, `f64x2`, plus shuffle/extract/replace functions with const-generic lane indexes.
- The arithmetic surface is organized by lane width and signedness: comparisons, bit operations, `abs`, `neg`, `popcnt`, `all_true`, `bitmask`, narrow/extend, shifts, add/sub/mul, saturating add/sub, min/max, averages, extended multiplication, pairwise extension, and float conversions.

## Control Flow

The file has a repeated wrapper pattern:

1. Convert a `v128` input to a concrete SIMD lane type with `as_i8x16`, `as_u32x4`, `as_f64x2`, and related helpers.
2. Execute either a generic SIMD intrinsic such as `simd_add`, `simd_sub`, `simd_cast`, `simd_shuffle`, `simd_select`, `simd_lt`, `simd_as`, `simd_shl`, `simd_shr`, or a linked LLVM Wasm intrinsic.
3. Convert the typed SIMD vector back into `v128`.

Const-generic lane operations perform compile-time bounds checks with `static_assert!`. Shift operations mask the scalar shift count before calling LLVM SIMD shift intrinsics so LLVM sees a valid per-lane shift amount while preserving Wasm semantics. Narrowing and min/max operations are implemented through compare/select sequences when there is no direct generic intrinsic matching the Wasm operation.

## Dependencies

- Internal imports: `crate::core_arch::simd`, `crate::intrinsics::simd::*`, `crate::mem`, and raw pointer helpers.
- Macro dependencies visible in the file include `types!`, `static_assert!`, and SIMD intrinsics/macros such as `simd_shuffle!`, `simd_extract!`, `simd_insert!`, and `simd_splat`.
- LLVM link names are part of the implementation contract for Wasm SIMD lowering.
- Tests depend on `stdarch_test::assert_instr` and local assertions inside the `#[cfg(test)]` module.

## Integration Points

- This module is the exported WebAssembly SIMD intrinsic layer consumed by Rust code using `core::arch::wasm32`.
- It integrates with rustc target feature checking through `#[target_feature(enable = "simd128")]`.
- `#[doc(alias(...))]` maps Rust APIs to Wasm instruction names such as `v128.load`, `i8x16.shuffle`, and `f64x2.promote_low_f32x4`.
- Stable attributes pin the public API to `wasm_simd` and related const-stability features.
- The signed and unsigned APIs often share implementations through `pub use` aliases where bitwise-identical operations have the same behavior.

## Risks

- Raw pointer load/store APIs are unsafe; callers must provide valid memory for the required byte width even though alignment is relaxed.
- Many functions rely on `mem::transmute` between `v128` and lane vector types. Layout assumptions are intentional but fragile if the underlying SIMD type definitions change.
- Lane indexes and shuffle selectors must remain compile-time bounded; incorrect bounds would cause miscompiles or invalid LLVM intrinsics.
- LLVM intrinsic link names are hard integration points. A renamed, removed, or semantically changed LLVM intrinsic would break code generation or behavior.
- Shift masking is subtle: removing it can introduce LLVM-level undefined behavior even if Wasm would mask shifts itself.
- Floating-point min/max and conversion behavior must match Wasm, especially for NaN, signed zero, nearest-even rounding, and saturating integer conversion.

## Test/Build Signals

- The file contains a large local `#[cfg(test)] mod tests` covering loads/stores, lane access, constants, shuffles, swizzles, bitmasks, narrowing, extension, dot products, conversions, popcount, promote/demote, extended multiplication, Q15 multiply, and pairwise add.
- `#[cfg_attr(test, assert_instr(...))]` checks that many wrappers lower to the expected Wasm SIMD instruction.
- Test execution requires a build configuration that supports the Wasm SIMD target feature and the `stdarch_test` harness.
- Build failures are likely to surface as missing LLVM intrinsic symbols, const-generic assertion failures, unstable/stability attribute drift, or target-feature mismatches.
