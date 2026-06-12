# Research: sources/rust/compiler/rustc_codegen_gcc/src/intrinsic/simd.rs

## Purpose

`simd.rs` implements the GCC backend lowering for Rust's generic SIMD intrinsics. It validates monomorphized vector and mask types, maps intrinsic names such as select, shuffle, gather/scatter, reductions, casts, comparisons, shifts, and arithmetic to libgccjit operations, and emits `InvalidMonomorphization` diagnostics when the type contract is violated.

## Important APIs/Data Structures

The central API is `generic_simd_intrinsic(bx, name, args, ret_ty, llret_ty, span) -> Result<RValue, ()>`. Important helpers include local validation macros, `simd_simple_float_intrinsic`, `vector_ty`, `gather`, and `simd_funnel_shift`. The main data structures are rustc `Ty`/layout metadata, `OperandRef` and `PlaceRef`, libgccjit `RValue` and `Type`, SIMD element counts, masks, and per-lane vectors created by the GCC builder.

## Control Flow

The function first handles special intrinsic names with early branches, then falls through a large name-dispatch that verifies argument vector shapes, extracts lanes, creates GCC vector or scalar operations, and assembles return values. Many operations decompose into per-lane extracts/inserts because libgccjit lacks a direct equivalent. Gather/scatter paths inspect pointer element counts and mask vectors, while reductions and comparisons construct accumulator-style expressions.

## Dependencies

Dependencies visible in the file include `gccjit`, `rustc_abi`, `rustc_codegen_ssa` SIMD comparison and type traits, rustc MIR operand/place wrappers, `rustc_middle::ty`, `rustc_span::sym`, and the local GCC `Builder`, `CodegenCx`, and sign-type utilities. Conditional `feature = "master"` code tracks rustc API differences.

## Integration Points

This file is called from the broader intrinsic lowering layer when rustc resolves a generic SIMD intrinsic for the GCC backend. Its result feeds GCC IR construction through `BuilderMethods`, and its diagnostics must match rustc_codegen_ssa expectations so UI tests remain backend-independent.

## Risks

Risks are high because SIMD intrinsics encode many ABI and semantic edge cases. Pointer vectors are represented differently in GCC, integer mask widths must match Rust's intrinsic contract, feature-gated rustc APIs can drift, and per-lane expansion can silently differ from LLVM behavior for poison, overflow, NaN, or target vector support.

## Test/Build Signals

Signals include compiling SIMD UI/codegen tests, `tests/compile/simd-ffi.rs`, and upstream SIMD intrinsic suites. Backend build failures often indicate rustc API drift; runtime or codegen failures usually identify a wrong lane count, mask conversion, cast, or vector element type.
