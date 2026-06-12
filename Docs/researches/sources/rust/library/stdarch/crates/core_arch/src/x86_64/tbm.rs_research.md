# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/tbm.rs

## Purpose

`tbm.rs` implements AMD Trailing Bit Manipulation intrinsics for x86_64.

## Important APIs/Data Structures

Public APIs include `_bextri_u64`, `_blcfill_u64`, `_blci_u64`, `_blcic_u64`, `_blcmsk_u64`, `_blcs_u64`, `_blsfill_u64`, `_blsic_u64`, `_t1mskc_u64`, and `_tzmsk_u64`. Most are const arithmetic formulas; `_bextri_u64` calls `llvm.x86.tbm.bextri.u64` with a const `CONTROL` immediate.

## Control Flow

Each wrapper is gated by `#[target_feature(enable = "tbm")]`. Bit formulas use wrapping add/sub/negation and bitwise logic to model the TBM instruction, while tests validate known low-bit patterns under the TBM feature.

## Dependencies

Dependencies are Rust integer wrapping operations, one LLVM TBM extern, const-generic legacy attributes, and `stdarch_test`.

## Integration Points

The module is re-exported from `x86_64/mod.rs` with stable x86 intrinsics despite TBM being an AMD-specific and now uncommon extension.

## Risks

Risks include availability on modern hardware, exact zero-input behavior, and preserving instruction lowering for formulas that LLVM might otherwise optimize differently.

## Test/Build Signals

Test/build signals include `assert_instr` mnemonics for all TBM operations and `simd_test(enable = "tbm")` functional checks.
