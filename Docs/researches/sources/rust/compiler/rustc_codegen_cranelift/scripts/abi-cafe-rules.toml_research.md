# Research: sources/rust/compiler/rustc_codegen_cranelift/scripts/abi-cafe-rules.toml

## Purpose

`abi-cafe-rules.toml` provides ABI Cafe expectation rules for target-specific known failures or unsupported types.

## Important APIs/Data Structures

The file defines target sections for AArch64 Linux, AArch64 macOS, x86_64 Windows, and wildcard `f16`/`f128` cases. Values mark unsupported pairs such as `cgclif_calls_cc`, `cc_calls_cgclif`, or all tests for certain floating types.

## Control Flow

ABI Cafe reads the rules file when invoked by `abi_cafe.rs`, filters or marks cases according to target cfg expressions, and then runs the requested ABI pairs.

## Dependencies

Dependencies are ABI Cafe's TOML rule schema, target cfg matching, and the pair names passed by the build system.

## Integration Points

It integrates directly with `./y.sh abi-cafe` through the `--rules` argument.

## Risks

Risks include stale rules hiding newly fixed behavior, missing rules causing known failures, and schema drift in ABI Cafe. Overbroad wildcard rules can reduce meaningful coverage.

## Test/Build Signals

Signals are ABI Cafe completing with expected skips/failures on listed targets and no TOML parse or unknown-rule errors.
