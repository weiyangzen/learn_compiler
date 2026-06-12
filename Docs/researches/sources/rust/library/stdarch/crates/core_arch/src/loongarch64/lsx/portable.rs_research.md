# Research: sources/rust/library/stdarch/crates/core_arch/src/loongarch64/lsx/portable.rs

## Purpose

This file implements LSX intrinsics that can be represented with Rust portable SIMD operations and shared `core_arch` helper macros. It avoids direct LLVM LoongArch intrinsic bindings for simple arithmetic, logic, comparison, shift, extraction/insertion, splat, and fused operation families.

## Important APIs and Data Structures

- Imports `super::super::{simd as ls, simd::*, *}` for LoongArch-specific SIMD helper functions and macros.
- Imports `crate::core_arch::simd::{self as cs, *}` and `crate::intrinsics::simd as is` to use generic SIMD operations such as add, sub, mul, comparisons, shifts, saturating arithmetic, ctpop, ctlz, sqrt, and fma.
- Uses `crate::mem::transmute` through the macro-generated implementations.
- Local helper functions `simd_pickev_*` and `simd_pickod_*` implement even/odd lane selection through `simd_shuffle!` for byte, halfword, word, and doubleword lane widths.
- Macro invocations such as `impl_vv!`, `impl_gv!`, `impl_sv!`, `impl_vvv!`, `impl_vuv!`, `impl_vug!`, `impl_vsv!`, `impl_vvvv!`, and `impl_vugv!` generate public LSX intrinsic wrappers with consistent feature gating, const-generic handling, vector transmutation, and intrinsic body calls.

## Control Flow

The file is mostly declarative. Each macro invocation maps one public LSX intrinsic name to a generic SIMD operation and a concrete vector lane type. At expansion time, the macros produce wrappers that convert between public LSX register types and lane-specific SIMD vectors, call the supplied intrinsic/helper operation, and convert the result back.

The only explicit function bodies are the `simd_pickev_*` and `simd_pickod_*` helpers. They concatenate the two input vectors in `simd_shuffle!(b, a, ...)` order and select fixed even or odd lane indices to model LSX pick-even and pick-odd semantics.

## Dependencies

- Depends on macro definitions and helper functions from the parent LoongArch SIMD support module, including arithmetic helpers such as `simd_andn`, `simd_orn`, `simd_nor`, `simd_shl`, `simd_shr`, `simd_bitclr`, `simd_bitset`, `simd_bitrev`, `simd_adda`, `simd_absd`, `simd_madd`, `simd_msub`, and floating negative multiply-add/subtract helpers.
- Depends on rustc SIMD intrinsics in `crate::intrinsics::simd` and `crate::core_arch::simd`.
- Depends on LSX public register types (`m128i`, `m128`, `m128d`) and lane vector aliases such as `i8x16`, `u8x16`, `f32x4`, and `f64x2`.
- The helper functions use `#[rustc_const_unstable(feature = "stdarch_const_helpers", issue = "none")]`.

## Integration Points

- Re-exported by `lsx/mod.rs` alongside the generated LLVM-backed wrappers, forming part of the same public LSX API.
- Shares naming and behavior conventions with `generated.rs`: all exported functions use `lsx_` names and operate on `m128*` register wrappers.
- Provides the implementation for intrinsics that have clear generic SIMD equivalents, leaving target-specific or hard-to-model instruction semantics to the generated file.
- Macro-based generation keeps LoongArch LSX aligned with other `stdarch` architecture modules that use shared implementation patterns.

## Risks

- Correctness depends on each macro invocation choosing the right lane type, signedness, immediate width, and scalar type. A single `u8x16` versus `i8x16` mismatch changes comparison, shift, or arithmetic semantics.
- Generic SIMD operations may not always match LSX edge-case behavior for overflow, division, floating-point NaNs, rounding, or signed shifts. Only operations with equivalent semantics should live here.
- The `simd_shuffle!` index arrays encode lane ordering directly; reversing operands or indices would silently change `vpickev`/`vpickod` behavior.
- Macro definitions live outside this file, so local review must consider both the invocation and the macro contract to understand generated attributes and safety behavior.
- Heavy use of transmute inside macro expansions has the same ABI/layout sensitivity as the generated intrinsic layer.

## Test and Build Signals

- Compile tests should instantiate representative macro families, including vector unary, vector binary, scalar/immediate, extraction, insertion, and four-operand fused operations.
- Runtime tests on LSX-capable hardware or emulation should compare results against scalar reference implementations for signed and unsigned lanes.
- Edge-case tests are important for division/remainder, saturating arithmetic, shifts by boundary amounts, floating-point operations with NaN/infinity, and even/odd pick helpers.
- Codegen tests can verify that portable SIMD wrappers still lower efficiently for LoongArch64 with `+lsx` enabled and do not regress into unnecessarily scalarized code.
