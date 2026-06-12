# Research: sources/rust/compiler/rustc_target/src/callconv/arm.rs

## Purpose
Implements ARM ABI classification, including AAPCS integer extension, aggregate coercion, and VFP homogeneous aggregate passing for hard-float non-variadic calls.

## Important APIs/Data Structures
- `is_homogeneous_aggregate`: detects up to four float/vector units for VFP register passing.
- `classify_ret` and `classify_arg`: mutate `ArgAbi` for returns and parameters.
- `compute_abi_info`: determines whether VFP homogeneous aggregate rules apply.

## Control Flow
`compute_abi_info` enables VFP if LLVM target ends with `hf`, the convention is not explicit `aapcs`, and the function is not variadic. Classification skips unsized values. Scalars are extended to 32 bits. Returns use indirect passing for aggregates larger than 32 bits unless VFP homogeneous aggregate classification applies. Arguments use indirect passing when required by layout, otherwise aggregate casts use consecutive `i32` or `i64` chunks based on alignment.

## Dependencies
Uses `rustc_abi::{ArmCall, CanonAbi, HasDataLayout, TyAbiInterface}`, shared `Reg`, `RegKind`, `Uniform`, and target spec access.

## Integration Points
Called from `FnAbi::adjust_for_foreign_abi` for `Arch::Arm`. It consumes `fn_abi.conv` and `fn_abi.c_variadic` to choose VFP behavior.

## Risks
The hard-float check depends on LLVM target naming. Variadic and explicit `aapcs` calls intentionally suppress VFP aggregate classification. Aggregate alignment choices affect backend register/stack placement.

## Test/Build Signals
Tests should cover hard-float homogeneous aggregates, variadic suppression, aggregate return indirection, scalar extension, and indirect non-rustic ABI cases.
