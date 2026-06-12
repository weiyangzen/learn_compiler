# Research: sources/rust/compiler/rustc_codegen_ssa/src/mir/constant.rs

## Purpose

`constant.rs` evaluates MIR constants during codegen and converts them into `OperandRef` values suitable for MIR lowering. It also contains special support for SIMD vector constants and old-style `simd_shuffle` index constants.

## Important APIs and data structures

- `FunctionCx::eval_mir_constant_to_operand` evaluates a `mir::ConstOperand` and wraps the resulting `mir::ConstValue` with `OperandRef::from_const`.
- `FunctionCx::eval_mir_constant` monomorphizes and evaluates a MIR constant with the current typing environment.
- `FunctionCx::eval_unevaluated_mir_constant_to_valtree` handles the restricted ValTree path needed by SIMD shuffle/vector constants.
- `FunctionCx::immediate_const_vector` builds a backend vector immediate from a ValTree-backed SIMD constant.

## Control flow

Normal constants go through `eval_mir_constant`: monomorphize `constant.const_`, evaluate it with `tcx` and `typing_env`, and expect success because mono item collection should already have rejected erroneous required constants. `eval_mir_constant_to_operand` then asks `OperandRef::from_const` to choose the backend operand representation.

SIMD vector constants follow `immediate_const_vector`. The function monomorphizes the SIMD type, extracts the lane type, obtains a ValTree from an unevaluated constant or const-generic value, walks the array field inside the SIMD ValTree, converts each scalar lane to the backend immediate scalar type, and returns `bx.const_vector`. If evaluation fails, it emits `ShuffleIndicesEvaluation` and returns an undef vector value.

## Dependencies

This file depends on MIR constant evaluation APIs, `ty::ValTree`, `BackendRepr`, `HasTyCtxt`, `HasTypingEnv`, `OperandRef`, `crate::errors`, and backend constant construction through `BuilderMethods`.

## Integration points

- `operand.rs` calls `eval_mir_constant_to_operand` for `mir::Operand::Constant`.
- `operand.rs` calls `immediate_const_vector` for numeric SIMD constants using vector ABI.
- `block.rs` uses `eval_mir_constant` while converting inline asm `const` operands.
- `debuginfo.rs` uses `eval_mir_constant_to_operand` for constant debug variables.

## Risks

- The ValTree helper is deliberately narrow and will ICE on unexpected constant forms; it assumes callers only use it for the SIMD shuffle/vector path.
- Constant evaluation success is assumed after monomorphization collection; regressions in collection can surface as codegen panics.
- SIMD vectors containing pointer elements are not supported by the immediate-vector path.
- The fallback undef vector is only acceptable after an emitted error and should not mask valid codegen failures.

## Test/build signals

Relevant signals include const-eval tests that reach codegen, SIMD constant and `simd_shuffle` tests, diagnostics for invalid shuffle indices, and backend IR tests checking vector immediates. Full compiler builds should catch ICEs from unexpected MIR constant forms.
