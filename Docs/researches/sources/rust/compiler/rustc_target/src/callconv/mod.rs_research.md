# Research: sources/rust/compiler/rustc_target/src/callconv/mod.rs

## Purpose
Defines the target-independent representation and dispatcher for Rust and foreign function ABIs. It owns pass modes, argument attributes, cast targets, `ArgAbi`, `FnAbi`, Rust ABI normalization, and architecture-specific ABI dispatch.

## Important APIs/Data Structures
- `PassMode`: `Ignore`, `Direct`, `Pair`, `Cast`, and `Indirect`.
- `ArgAttribute`, `ArgExtension`, and `ArgAttributes`: compact LLVM-relevant argument attribute model.
- `Uniform` and `CastTarget`: describe casted ABI-level register/chunk layouts.
- `ArgAbi`: stores a type layout and pass mode, with mutators such as `make_indirect`, `pass_by_stack_offset`, `extend_integer_width_to`, and `cast_to`.
- `FnAbi`: stores argument/return ABI plus variadic, convention, and unwind metadata.
- `RiscvInterruptKind`: small metadata enum for RISC-V interrupt ABI naming.

## Control Flow
`ArgAbi::new` derives a default pass mode from layout backend representation. `FnAbi::adjust_for_foreign_abi` dispatches by target architecture and selected extern ABI to architecture modules. `FnAbi::adjust_for_rust_abi` first applies selected target-specific Rust ABI adjustments, then normalizes large returns, small aggregates, and SIMD arguments according to Rust ABI rules. ABI equality helpers compare only ABI-significant details.

## Dependencies
Uses `rustc_abi` for layouts, registers, scalar metadata, and data layout; `rustc_macros::StableHash`; `crate::spec` for target architecture, ABI names, and x86 options. Imports every callconv architecture module.

## Integration Points
This is the central surface consumed by rustc middle/codegen ABI computation. Architecture modules mutate `FnAbi` through the helpers defined here. Backend code consumes the resulting `PassMode` and attributes.

## Risks
Pass-mode mutations panic if applied to incompatible states, so architecture classifiers must respect current modes. Rust ABI normalization deliberately encodes backend portability assumptions, especially for large returns and SIMD. Adding a target requires updating module imports and dispatch.

## Test/Build Signals
Build signals include static size assertions for `ArgAbi` and `FnAbi`, enum exhaustiveness, and module dispatch compilation. Tests should cover ABI equality, small aggregate casting, byval alignment, SIMD indirect Rust ABI, and representative foreign ABI dispatch.
