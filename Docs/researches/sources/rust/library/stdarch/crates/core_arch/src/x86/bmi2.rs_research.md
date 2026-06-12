# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/bmi2.rs

## Purpose

This file implements 32-bit x86 BMI2 intrinsics for multiplication without flag effects, high-bit zeroing, parallel bit deposit, and parallel bit extract. It provides stable scalar wrappers matching Intel intrinsic names and uses a mix of pure Rust arithmetic and linked LLVM x86 intrinsics.

## Important APIs and Data Structures

The public APIs are `_mulx_u32`, `_bzhi_u32`, `_pdep_u32`, and `_pext_u32`. All are annotated with `#[target_feature(enable = "bmi2")]` and stable under `simd_x86` since 1.27.0.

The file uses only scalar `u32` and `u64` data. `_mulx_u32` takes two `u32` operands and a mutable `u32` reference for the high half, returning the low half. The bit permutation APIs take a source value and a mask or index and return a `u32`.

## Control Flow

`_mulx_u32` is implemented in pure Rust: cast operands to `u64`, multiply, write the high 32 bits through `hi`, and return the low 32 bits. It is const-capable under `stdarch_const_x86`.

`_bzhi_u32`, `_pdep_u32`, and `_pext_u32` delegate directly to LLVM intrinsics declared in the extern block. There is no runtime dispatch, fallback, or internal loop.

## Dependencies

Production dependencies are the LLVM intrinsic declarations `llvm.x86.bmi.bzhi.32`, `llvm.x86.bmi.pdep.32`, and `llvm.x86.bmi.pext.32`. Test-only dependencies are `stdarch_test::assert_instr`, `stdarch_test::simd_test`, and `crate::core_arch::assert_eq_const`.

The file includes a documented LLVM codegen caveat for `_mulx_u32`: tests assert `imul` on x86_64 and `mul` on x86 because of a noted LLVM bug where the expected instruction should be `mulxl`.

## Integration Points

The module integrates into `core::arch::x86` and `std::arch::x86` as the BMI2 scalar intrinsic set. The wrapper names and semantics match Intel's Intrinsics Guide. Codegen integration is verified with instruction assertions for `bzhi`, `pdep`, and `pext`, plus architecture-specific expectations for `_mulx_u32`.

## Risks

The main semantic risk is the difference between architectural flag behavior and Rust expressions. `_mulx_u32` is documented as unsigned multiply without affecting flags, but the wrapper exposes only the result pair; pure Rust multiplication is acceptable for value semantics but does not itself model flags.

For `_bzhi_u32`, boundary behavior for indexes at or above operand width depends on the LLVM intrinsic matching BMI2 semantics. For `_pdep_u32` and `_pext_u32`, masks with sparse or no bits are common edge cases and must preserve exact deposit/extract ordering.

The mutable reference in `_mulx_u32` is safer than a raw pointer but still creates aliasing expectations: callers should not depend on unusual aliasing between `hi` and values used to compute the inputs.

## Test and Build Signals

Tests run under `#[simd_test(enable = "bmi2")]`. They check fixed examples for `_pext_u32` and `_pdep_u32` using two masks, `_bzhi_u32` zeroing above bit index 5, and `_mulx_u32` producing expected high and low halves for a value near `u32::MAX`.

Instruction assertions expect `bzhi`, `pdep`, and `pext`; `_mulx_u32` has architecture-specific assertions due to the documented LLVM issue. No project build was run for this report; findings are from direct inspection of the listed source file only.
