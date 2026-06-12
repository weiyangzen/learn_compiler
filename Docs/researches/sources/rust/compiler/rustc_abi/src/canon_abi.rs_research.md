# Research: sources/rust/compiler/rustc_abi/src/canon_abi.rs

## Purpose
`canon_abi.rs` defines canonical calling-convention categories used for codegen decisions after frontend ABI spelling has been parsed as `ExternAbi`. It erases syntactic aliases while preserving distinctions that still affect target lowering.

## Important APIs/Data Structures
The main enum is `CanonAbi`, with variants for C, Rust-family ABIs, custom ABI, Swift, Arm-specific calls, GPU kernels, interrupts, and x86-family calls. Supporting enums are `InterruptKind`, `X86Call`, and `ArmCall`.

## Control Flow
`CanonAbi::is_rustic_abi` identifies Rust-controlled conventions. `fmt::Display` maps each canonical ABI back to an `ExternAbi` variant that shares an ABI string and then prints that spelling. Nested target-specific enums keep matching explicit while allowing code to ignore whole ABI families when appropriate.

## Dependencies
The file depends on `std::fmt`, `ExternAbi`, and optionally `rustc_macros::StableHash`. It uses the string table owned by `ExternAbi::as_str` through display conversion.

## Integration Points
This file sits between frontend ABI syntax and backend call lowering. It lets diagnostics and codegen talk about a smaller ABI directive set while still being able to display recognized ABI names.

## Risks
Display output intentionally chooses a representative spelling and may lose unwind or alias information. New frontend ABI variants must be reflected here if they need canonical codegen handling. The comments warn that canonicalization is a directive, not necessarily the target's actual low-level ABI after all aliases are resolved.

## Test/Build Signals
Build signals are exhaustive matching failures when enum variants change and nightly stable-hash derivation. Behavioral signals come from ABI lowering and diagnostics that print canonical ABI names.
