# Research: sources/rust/compiler/rustc_target/src/callconv/amdgpu.rs

## Purpose
Implements a simple AMDGPU calling convention adjustment for rustc's `FnAbi`, mainly integer extension and indirect passing for non-rustic aggregate cases.

## Important APIs/Data Structures
- `classify_ret`: extends return integer width to 32 bits.
- `classify_arg`: passes layout-mandated indirect arguments indirectly, otherwise extends integer width to 32 bits.
- `compute_abi_info`: entry point called by central ABI dispatch.

## Control Flow
The entry point classifies the return unless ignored, then iterates non-ignored arguments. Arguments are first checked with `pass_indirectly_in_non_rustic_abis`; those become `PassMode::Indirect`. Remaining direct scalar integer values are marked for extension to 32 bits.

## Dependencies
Uses `rustc_abi::{HasDataLayout, TyAbiInterface}` and `crate::callconv::{ArgAbi, FnAbi}`.

## Integration Points
`callconv/mod.rs` calls this for `Arch::AmdGpu` foreign ABI adjustment. It relies on shared `ArgAbi` helpers to mutate pass modes and attributes.

## Risks
The implementation is deliberately minimal; aggregate and vector special cases are mostly delegated to default layout behavior or backend lowering. If AMDGPU C ABI rules become more precise in rustc, this file will need expansion.

## Test/Build Signals
Build validates generic trait bounds and central dispatch. Tests should check aggregate indirect handling and 32-bit extension attributes on small scalar arguments and returns.
