# Research: sources/rust/compiler/rustc_target/src/callconv/powerpc64.rs

## Purpose
Implements PowerPC64 ABI classification for ELFv1, ELFv2, and AIX, including homogeneous aggregate handling, AIX byval aggregate arguments, scalar extension, and indirect large returns.

## Important APIs/Data Structures
- `ABI`: `ELFv1`, `ELFv2`, and `AIX`.
- `is_homogeneous_aggregate`: detects float/vector homogeneous aggregates, with ELFv1/AIX allowing only one-member transparent passing and ELFv2 allowing up to eight.
- `classify`: shared return/argument classifier parameterized by ABI and `is_ret`.
- `compute_abi_info`: selects ABI from target `llvm_abiname`, OS, or endian.

## Control Flow
Ignored and unsized values are skipped. Non-return non-rustic indirect values become indirect. Scalars extend to 64 bits. AIX aggregate arguments use `pass_by_stack_offset(Some(align 8))`; ELFv1/AIX aggregate returns are indirect. Homogeneous aggregates are cast to consecutive units. Other aggregates are cast to integer chunks or returned indirectly if too large.

## Dependencies
Uses `rustc_abi::{Endian, HasDataLayout, TyAbiInterface}` and shared `Align`, `ArgAbi`, `FnAbi`, `Reg`, `RegKind`, `Uniform`, plus target spec `LlvmAbi` and `Os`.

## Integration Points
Called for `Arch::PowerPC64`. ABI choice is driven by target options used elsewhere in target specification.

## Risks
ABI selection fallback by endian must match target specs. AIX byval alignment intentionally differs from type alignment. Homogeneous aggregate limits differ by ABI and must match Clang/backend behavior.

## Test/Build Signals
Tests should cover ELFv1 versus ELFv2 aggregate returns, AIX byval arguments, HFA/HVA classification, endian fallback, and large aggregate return indirection.
