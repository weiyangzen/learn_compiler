# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/bmi.rs

## Purpose

`bmi.rs` implements x86_64 BMI1 bit-manipulation intrinsics for extraction, inverted and, low-bit isolation/masking/reset, and trailing-zero count.

## Important APIs/Data Structures

Public APIs are `_bextr_u64`, `_bextr2_u64`, `_andn_u64`, `_blsi_u64`, `_blsmsk_u64`, `_blsr_u64`, `_tzcnt_u64`, and `_mm_tzcnt_64`. Most are `const fn` wrappers over Rust bit operations; `_bextr2_u64` calls the `llvm.x86.bmi.bextr.64` intrinsic.

## Control Flow

`_bextr_u64` packs `start` and `len` into the BMI control word and delegates to `_bextr2_u64`. Arithmetic wrappers compute the corresponding instruction semantics directly, while tests run under `#[simd_test(enable = "bmi1")]` and assert representative bit patterns.

## Dependencies

Dependencies are the core Rust integer methods, one LLVM extern for BEXTR, `#[target_feature(enable = "bmi1")]`, conditional `cfg(not(target_arch = "x86"))` selection, and `stdarch_test` instruction assertions.

## Integration Points

The file is re-exported by `x86_64/mod.rs` as part of the stable x86 SIMD intrinsic surface and shares names and semantics with Intel BMI1 intrinsics.

## Risks

Risks include exact zero-input flag semantics not being observable in the pure Rust wrappers, x86 versus x86_64 cfg differences, and accidental changes to const behavior or wrapping arithmetic.

## Test/Build Signals

Test/build signals include `assert_instr` checks for `bextr`, `andn`, `blsi`, `blsmsk`, `blsr`, and `tzcnt`, plus const tests through `assert_eq_const`; a TODO notes missing explicit zero-input coverage for `_blsr_u64`.
