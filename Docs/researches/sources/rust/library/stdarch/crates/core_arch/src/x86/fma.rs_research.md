# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/fma.rs

## Purpose

This file implements the x86 FMA intrinsic family for fused multiply-add, fused multiply-subtract, alternating add/subtract, and negated multiply variants over 128-bit and 256-bit single- and double-precision vectors. It mirrors Intel intrinsic names and provides const-capable wrappers under the unstable `stdarch_const_x86` feature.

## Important APIs and Data Structures

The public API surface includes packed forms for `__m128`, `__m256`, `__m128d`, and `__m256d`: `_mm_fmadd_*`, `_mm256_fmadd_*`, `_mm_fmaddsub_*`, `_mm256_fmaddsub_*`, `_mm_fmsub_*`, `_mm256_fmsub_*`, `_mm_fmsubadd_*`, `_mm256_fmsubadd_*`, `_mm_fnmadd_*`, `_mm256_fnmadd_*`, `_mm_fnmsub_*`, and `_mm256_fnmsub_*`. Scalar low-lane forms include `_mm_fmadd_sd`, `_mm_fmadd_ss`, `_mm_fmsub_sd`, `_mm_fmsub_ss`, `_mm_fnmadd_sd`, `_mm_fnmadd_ss`, `_mm_fnmsub_sd`, and `_mm_fnmsub_ss`.

The primary data structures are public x86 floating vector wrappers imported from `crate::core_arch::x86::*`. Helper intrinsics `simd_fma`, `simd_neg`, `fmaf32`, and `fmaf64` provide fused arithmetic and negation building blocks.

## Control Flow

Most packed functions are single-expression wrappers around `simd_fma(a, b, c)` or `simd_fma(a, b, simd_neg(c))`. Negated multiply variants use `simd_neg(a)` before the fused operation.

Alternating add/subtract forms compute both add and subtract vectors, then select lane patterns with `simd_shuffle!`. For example, `fmaddsub` combines `(a*b)+c` and `(a*b)-c` lanes, while `fmsubadd` uses the opposite alternation.

Scalar forms preserve the upper lanes of the first operand. They compute the fused result for the low `f32` or `f64` lane with `fmaf32` or `fmaf64`, then insert the result into lane zero of `a` using `simd_insert!`.

All public functions require `#[target_feature(enable = "fma")]`. There is no runtime dispatch or explicit LLVM extern block in this file.

## Dependencies

The file imports x86 vector helpers from `crate::core_arch::x86::*`, SIMD helpers `simd_fma` and `simd_neg`, and scalar fused multiply-add intrinsics `fmaf32` and `fmaf64`. Test-only dependencies are `stdarch_test::assert_instr`, `stdarch_test::simd_test`, and `crate::core_arch::assert_eq_const`.

## Integration Points

This module integrates with the stable x86 stdarch API under `simd_x86` since 1.27.0. The wrapper names and lane semantics follow Intel's Intrinsics Guide and the module header cites Intel and AMD architecture manuals.

The codegen integration point is instruction selection from generic fused operations to FMA instructions. `assert_instr` attributes check mnemonics such as `vfmadd`, `vfmaddsub`, `vfmsub`, `vfmsubadd`, `vfnmadd`, and `vfnmsub`; some single-precision subtract forms expect a more specific mnemonic such as `vfmsub213ps`.

## Risks

Fused arithmetic semantics are the central risk. Replacing `simd_fma`, `fmaf32`, or `fmaf64` with separate multiply and add operations would change rounding and exception behavior. Negated forms must negate the correct operand while preserving fused rounding.

Lane alternation is another risk. The `simd_shuffle!` index arrays encode which lanes receive add versus subtract results, and an off-by-one or lane-width mismatch would produce plausible but wrong values.

Scalar forms must preserve upper lanes from `a`, not from `b` or `c`. This preservation behavior is visible and tested. Floating edge cases such as NaN, signed zero, infinity, and exception flags are not exhaustively covered by the simple arithmetic tests.

## Test and Build Signals

The test module contains one `#[simd_test(enable = "fma")]` per public intrinsic family. Inputs are small fixed vectors; expected results verify packed operations, scalar low-lane replacement, upper-lane preservation, alternating add/subtract patterns, and negated multiply behavior. Many tests are `const fn`, exercising const-compatible wrappers.

Instruction assertions provide codegen coverage across the family. No project build was run for this report; findings are from direct inspection of the listed source file only.
