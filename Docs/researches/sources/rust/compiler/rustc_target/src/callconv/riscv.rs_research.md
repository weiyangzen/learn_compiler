# Research: sources/rust/compiler/rustc_target/src/callconv/riscv.rs

## Purpose
Implements RISC-V ELF psABI classification for integer and floating-point argument registers, aggregate decomposition, variadic handling, return-area pointer accounting, and Rust ABI integer extension.

## Important APIs/Data Structures
- `RegPassKind` and `FloatConv`: track first and second register-passable fields.
- `should_use_fp_conv_helper` / `should_use_fp_conv`: recursively classify eligible float or mixed aggregates.
- `classify_ret` and `classify_arg`: apply XLEN/FLEN, aggregate size thresholds, available GPR/FPR counters, and vararg rules.
- `extend_integer_width`: sign-extends 32-bit integers on wider XLEN targets.

## Control Flow
`compute_abi_info` derives FLEN from `llvm_abiname`, XLEN from pointer size, initializes eight GPRs and eight FPRs, classifies the return, then arguments in order. Non-vararg FP aggregates use FPRs when available. Values larger than `2 * XLEN` become indirect if aggregate-like and consume a GPR. Aggregates up to one or two XLENs are cast to integer chunks. Varargs may align GPR usage for >XLEN arguments.

## Dependencies
Uses detailed layout APIs from `rustc_abi` and shared `ArgAbi`, `ArgExtension`, `CastTarget`, `PassMode`, `Uniform`, plus target spec `LlvmAbi`.

## Integration Points
Called for `Arch::RiscV32` and `RiscV64`; `compute_rust_abi_info` is invoked by Rust ABI normalization in `callconv/mod.rs`.

## Risks
Recursive aggregate logic must match psABI and Clang, including transparent unions and field ordering. Register counters are stateful and affect all subsequent arguments. Scalable vectors are rejected from FP-conv handling.

## Test/Build Signals
Tests should cover hard-float ABI names, mixed float/integer structs, varargs, >2*XLEN indirection, GPR alignment, return-area GPR consumption, and Rust ABI extension attributes.
