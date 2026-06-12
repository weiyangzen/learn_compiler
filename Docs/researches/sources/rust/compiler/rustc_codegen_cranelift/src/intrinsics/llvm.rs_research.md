# Research: sources/rust/compiler/rustc_codegen_cranelift/src/intrinsics/llvm.rs

## Purpose

This file emulates selected LLVM intrinsics whose symbol names start with `llvm.`. It dispatches architecture-specific intrinsics to AArch64 or x86 modules and lowers a small generic set directly to Cranelift operations or panic traps.

## Important APIs/Data Structures

- `codegen_llvm_intrinsic_call(fx, intrinsic, args, ret, target, span)`: top-level LLVM intrinsic dispatcher.
- Architecture dispatch prefixes: `llvm.aarch64` and `llvm.x86`.
- Generic handled intrinsics: `llvm.prefetch`, vector `llvm.ctlz.v*`, vector `llvm.ctpop.v*`, vector `llvm.fma.v*`, `llvm.fptosi.sat.v4i32.v4f32`, and vector `llvm.roundeven.v*`.
- Shared SIMD helpers from `intrinsics/mod.rs`: `simd_for_each_lane` and `simd_trio_for_each_lane`.

## Control Flow

The function first delegates AArch64 and x86 names. Generic matches then either do nothing for `llvm.prefetch`, apply lane-wise Cranelift operations for count-leading-zero, population count, fused multiply-add, saturated float-to-signed-int conversion, and round-to-nearest-even, or warn and lower unsupported intrinsics to a nounwind panic. Handled intrinsics jump to the expected return block.

## Dependencies

The file depends on `crate::intrinsics::*` for the argument macro and SIMD helpers, the local prelude for codegen context/value types, architecture-specific LLVM intrinsic modules, and `crate::base::codegen_panic_nounwind` for unsupported fallback lowering.

## Integration Points

Regular intrinsic codegen in `intrinsics/mod.rs` re-exports and calls this function for LLVM-named intrinsics. Architecture-specific modules share the same return-block convention, so the generic dispatcher is a narrow routing layer between symbol names and target-specific emulation.

## Risks

- Unsupported intrinsic fallback emits a warning and runtime panic path rather than a compile-time fatal error.
- The dispatcher assumes all supported LLVM intrinsics used by the standard library return to a `target` block.
- Prefix-based architecture dispatch means similarly named intrinsics are entirely delegated to architecture modules.
- Generic vector handling relies on lane layouts matching the expected return layout.

## Test/Build Signals

Signals include stdarch or codegen tests for generic vector LLVM intrinsics, unsupported intrinsic warning plus trap path, and target-specific dispatch for x86 and AArch64 names. Cranelift verifier errors would indicate lane result types or destination layouts do not match.
