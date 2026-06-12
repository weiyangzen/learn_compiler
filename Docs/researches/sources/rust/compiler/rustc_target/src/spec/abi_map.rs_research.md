# Research: sources/rust/compiler/rustc_target/src/spec/abi_map.rs

## Purpose
Maps parsed `ExternAbi` values to canonical `CanonAbi` values for a specific target. It centralizes architecture/OS-dependent ABI validity, deprecation, and lowering decisions.

## Important APIs/Data Structures
Primary items are `AbiMap`, `AbiMapping`, `AbiMap::from_target`, and `AbiMap::canonize_abi`. Internal classifiers are `ArchKind`, `OsKind`, and `ArmVer`.

## Control Flow
`from_target` reduces the full `Target` to relevant arch and OS categories. `canonize_abi` first rejects Swift on non-Apple platforms, then pattern-matches `(ExternAbi, ArchKind)` plus OS and varargs state to return `Direct`, `Deprecated`, or `Invalid` mappings.

## Dependencies
Uses `rustc_abi` ABI enums (`ExternAbi`, `CanonAbi`, `ArmCall`, `X86Call`, interrupt kinds) and target fields from `crate::spec::{Arch, Target}`.

## Integration Points
Called when target specs and compiler ABI lowering need to canonicalize extern ABI names. It is also used by target JSON parsing for `entry_abi`.

## Risks
Invalid/deprecated distinctions affect diagnostics and whether code reaches codegen. `System` ABI behavior on Windows x86 depends on `has_c_varargs`, so incorrect call-site context changes ABI.

## Test/Build Signals
ABI mapping unit tests should cover all extern ABI variants by architecture, Windows x86 varargs, Apple Swift, Thumb v8-M CMSE, GPU kernels, and interrupt ABIs.
