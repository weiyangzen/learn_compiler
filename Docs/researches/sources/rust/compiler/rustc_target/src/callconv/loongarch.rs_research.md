# Research: sources/rust/compiler/rustc_target/src/callconv/loongarch.rs

## Purpose
Implements LoongArch ABI classification for integer and floating-point register passing, aggregate decomposition, variadic handling, return-area pointer accounting, and Rust ABI integer extension.

## Important APIs/Data Structures
- `RegPassKind` and `FloatConv`: classify one or two fields as float, integer, float pair, or mixed pair.
- `should_use_fp_conv_helper` / `should_use_fp_conv`: recursively inspect layouts for FP aggregate register conventions.
- `classify_ret` and `classify_arg`: apply LoongArch psABI rules using XLEN, FLEN, available GPRs/FPRs, and variadic status.
- `extend_integer_width`: applies LoongArch-specific sign extension for 32-bit ints on 64-bit targets.

## Control Flow
`compute_abi_info` derives XLEN from pointer size and FLEN from `llvm_abiname`, initializes eight GPR and eight FPR slots, classifies the return, then classifies arguments in order. FP aggregate conventions are skipped for varargs. Values larger than `2 * XLEN` are indirect if aggregate-like and consume a GPR. Aggregates up to XLEN or `2 * XLEN` are cast to integer chunks; scalars are extended when a GPR is available.

## Dependencies
Uses layout internals from `rustc_abi` (`BackendRepr`, `FieldsShape`, `Variants`, `TyAndLayout`) and shared callconv types (`ArgAbi`, `ArgExtension`, `CastTarget`, `PassMode`, `Uniform`) plus `HasTargetSpec`/`LlvmAbi`.

## Integration Points
Central dispatch calls this for `LoongArch32` and `LoongArch64`. Rust ABI adjustment calls `compute_rust_abi_info` to set integer extension attributes consistently.

## Risks
Recursive aggregate analysis must match the psABI, especially transparent unions, arrays, field offsets, and unsupported scalable vectors. Register availability accounting affects later arguments and vararg alignment.

## Test/Build Signals
Tests should cover FLEN variants, mixed float/integer structs, varargs, >2*XLEN indirect cases, return-area GPR consumption, and 32-bit integer sign extension on 64-bit targets.
