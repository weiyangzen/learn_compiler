# Research: sources/rust/compiler/rustc_target/src/callconv/aarch64.rs

## Purpose
Implements AArch64 foreign ABI classification, including AAPCS, Darwin PCS, Win64 variant selection, homogeneous aggregate handling, and Rust softfloat ABI adjustments.

## Important APIs/Data Structures
- `AbiKind`: `AAPCS`, `DarwinPCS`, and `Win64`.
- `is_homogeneous_aggregate`: detects up to four addressable float/vector members for uniform register passing.
- `softfloat_float_abi`: casts float scalars and float-containing scalar pairs to integer register representations on softfloat targets.
- `compute_abi_info` and `compute_rust_abi_info`: public module entry points used by `callconv/mod.rs`.

## Control Flow
Return and argument classification skip unsized and scalable-vector layouts. Non-aggregates may get Darwin integer extension and softfloat casts. Aggregates first try homogeneous aggregate classification, then cast values up to 128 bits to `i64`/`i128` uniform chunks, otherwise pass indirectly. Arguments additionally honor `pass_indirectly_in_non_rustic_abis`.

## Dependencies
Uses `rustc_abi` layout primitives and `crate::callconv::{ArgAbi, FnAbi, Reg, RegKind, Uniform}` plus target spec access for Darwin, Windows, and softfloat decisions.

## Integration Points
`FnAbi::adjust_for_foreign_abi` selects `AbiKind` from target OS and calls `compute_abi_info`. `adjust_for_rust_abi` invokes `compute_rust_abi_info` for AArch64 softfloat Rust ABI consistency.

## Risks
Darwin extension rules and softfloat behavior are ABI-sensitive. Homogeneous aggregate limits must match AAPCS/Clang behavior. The Win64 variant currently shares most logic, so any future Windows-specific divergence needs explicit handling.

## Test/Build Signals
ABI tests should cover Darwin small integer extension, softfloat float casts, homogeneous aggregate register passing, over-128-bit aggregate indirection, and scalable-vector no-op behavior.
