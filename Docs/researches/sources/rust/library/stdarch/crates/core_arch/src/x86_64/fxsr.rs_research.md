# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/fxsr.rs

## Purpose

`fxsr.rs` wraps x86_64 FXSAVE64 and FXRSTOR64 for saving and restoring legacy floating-point, MMX, XMM, and MXCSR state.

## Important APIs/Data Structures

The public unsafe APIs are `_fxsave64(mem_addr: *mut u8)` and `_fxrstor64(mem_addr: *const u8)`, which call LLVM externs `llvm.x86.fxsave64` and `llvm.x86.fxrstor64`.

## Control Flow

Each function is a target-feature-gated direct call to the corresponding LLVM intrinsic. Tests allocate a 512-byte, 16-byte-aligned `FxsaveArea`, save state, restore it, and save again.

## Dependencies

Dependencies include LLVM FXSAVE/FXRSTOR intrinsics, `#[target_feature(enable = "fxsr")]`, test-only `stdarch_test`, and architecture requirements for 512-byte aligned save areas.

## Integration Points

The module is re-exported from `x86_64/mod.rs` as part of the stable x86 intrinsic set and is conceptually adjacent to `xsave.rs` for wider processor-state management.

## Risks

Risks include raw pointer validity, 16-byte alignment, CPU privilege/feature availability, and stateful side effects that Miri cannot model.

## Test/Build Signals

Test signals are `simd_test(enable = "fxsr")`, `assert_instr(fxsave64/fxrstor64)`, and Miri ignores for register save/restore behavior.
