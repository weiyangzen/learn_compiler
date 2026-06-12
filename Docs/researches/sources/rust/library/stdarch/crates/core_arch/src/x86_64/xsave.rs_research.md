# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/xsave.rs

## Purpose

`xsave.rs` wraps x86_64 XSAVE-family processor-state save and restore intrinsics.

## Important APIs/Data Structures

Public unsafe APIs are `_xsave64`, `_xrstor64`, `_xsaveopt64`, `_xsavec64`, `_xsaves64`, and `_xrstors64`. Each splits a `u64` mask into high and low `u32` arguments for the corresponding LLVM extern.

## Control Flow

Each function is a target-feature-gated direct call to an LLVM intrinsic. Save functions take mutable memory, restore functions take const memory, and tests save/restore all-register masks through `XsaveArea` under the relevant features.

## Dependencies

Dependencies include LLVM xsave/xrstor externs, target features `xsave`, `xsaveopt`, `xsavec`, and `xsaves`, plus shared x86 test helpers.

## Integration Points

The module is re-exported from `x86_64/mod.rs` and is the extended-state counterpart to the legacy FXSR wrappers.

## Risks

Risks include raw pointer validity, required 64-byte alignment, OS-enabled XCR0 state, mask correctness, and Miri inability to model register-state side effects.

## Test/Build Signals

Test signals are feature-gated `simd_test` cases for xsave, xsaveopt, and xsavec with Miri ignores, plus `assert_instr` checks for each exposed mnemonic.
