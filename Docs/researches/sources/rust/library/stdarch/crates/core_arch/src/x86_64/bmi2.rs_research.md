# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/bmi2.rs

## Purpose

`bmi2.rs` implements x86_64 BMI2 intrinsics for flag-independent multiplication and bit deposit/extract operations.

## Important APIs/Data Structures

The exported functions are `_mulx_u64`, `_bzhi_u64`, `_pdep_u64`, and `_pext_u64`. `_mulx_u64` writes the high half through `&mut u64`; the other functions call LLVM externs `llvm.x86.bmi.bzhi.64`, `llvm.x86.bmi.pdep.64`, and `llvm.x86.bmi.pext.64`.

## Control Flow

`_mulx_u64` widens operands to `u128`, stores the high 64 bits, and returns the low 64 bits. The mask-based functions are thin target-feature-gated wrappers, and tests exercise known masks and products under `#[simd_test(enable = "bmi2")]`.

## Dependencies

Dependencies include BMI2 target-feature gating, LLVM intrinsic declarations, Rust `u128` arithmetic for the const multiplication path, and `stdarch_test`.

## Integration Points

The module is re-exported from `x86_64/mod.rs` beside BMI1 and TBM support, giving stable x86_64 access to BMI2 operations from `core::arch` or `std::arch`.

## Risks

Risks are LLVM intrinsic signature mismatches, subtle index handling for `_bzhi_u64`, and the fact that `_mulx_u64` models only the value result while hardware flag behavior is intentionally not represented.

## Test/Build Signals

Test signals are `assert_instr` for `mul`, `bzhi`, `pdep`, and `pext`, and unit cases that compare pdep/pext masks, zero-high behavior, and const multiplication output.
