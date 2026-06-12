# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/bmi1.rs

## Purpose

This file implements 32-bit x86 BMI1 bit-manipulation intrinsics in Rust's `core_arch` layer. It exposes stable wrappers for bit extraction, bitwise AND-not, lowest-set-bit operations, and trailing-zero count. Several wrappers are implemented as pure Rust integer expressions, while the `bextr` family binds to an LLVM x86 intrinsic.

## Important APIs and Data Structures

The public APIs are `_bextr_u32`, `_bextr2_u32`, `_andn_u32`, `_blsi_u32`, `_blsmsk_u32`, `_blsr_u32`, `_tzcnt_u16`, `_tzcnt_u32`, and `_mm_tzcnt_32`. All require `#[target_feature(enable = "bmi1")]`.

The file works only with scalar integer types: `u16`, `u32`, and `i32` for the `_mm_tzcnt_32` return value. There are no vector data structures. The `_bextr_u32` wrapper constructs the BMI1 control word from `start` and `len`; `_bextr2_u32` takes that control word directly.

## Control Flow

The file is flat and deterministic. `_bextr_u32` masks `start` and `len` to 8 bits, packs them into control bits `[7:0]` and `[15:8]`, then delegates to `_bextr2_u32`. `_bextr2_u32` calls the linked `llvm.x86.bmi.bextr.32` intrinsic.

The remaining functions are pure integer operations: `_andn_u32` returns `!a & b`; `_blsi_u32` returns `x & x.wrapping_neg()`; `_blsmsk_u32` returns `x ^ (x.wrapping_sub(1))`; `_blsr_u32` returns `x & (x.wrapping_sub(1))`; trailing-zero functions call `trailing_zeros()` and cast as needed. Const-capable functions are marked with `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`.

## Dependencies

The only production dependency is the `unsafe extern "C"` declaration for `llvm.x86.bmi.bextr.32`. Test builds import `stdarch_test::assert_instr`, `stdarch_test::simd_test`, `crate::core_arch::assert_eq_const`, and the x86 module prelude.

## Integration Points

This module integrates with Rust's x86 intrinsic namespace and follows Intel intrinsic naming. The wrappers provide stable `simd_x86` APIs dating to Rust 1.27.0, except `_tzcnt_u16`, which is stable under `simd_x86_updates` since 1.82.0.

The `assert_instr` attributes check that wrappers compile to expected BMI1 instructions such as `bextr`, `andn`, `blsi`, `blsmsk`, `blsr`, and `tzcnt`. The pure Rust implementations rely on LLVM recognizing idioms under the enabled target feature.

## Risks

Instruction and arithmetic flag semantics are not modeled in the Rust return values. For example, BMI1 instructions set flags, but these wrappers expose only scalar results. That is appropriate for stdarch intrinsic contracts but means the pure Rust forms must only be used where flags are irrelevant.

Zero input edge cases are important for `_blsmsk_u32`, `_blsr_u32`, and trailing-zero functions. The implementation uses wrapping arithmetic to match architectural bit behavior, and tests note a TODO for `_blsr_u32` zero behavior. `bextr` control packing masks inputs to 8 bits, so callers expecting wider lengths or starts will get Intel-style truncated control fields.

## Test and Build Signals

The test module uses `#[simd_test(enable = "bmi1")]`. It checks representative bit extraction, truth-table cases for `_andn_u32`, lowest-set-bit isolation and masks, trailing-zero counts including zero inputs, and expected scalar results. Many tests are `const fn`, which also exercises const-compatible implementations.

Instruction assertions cover each public API family. No project build was run for this report; findings are from direct inspection of the listed source file only.
