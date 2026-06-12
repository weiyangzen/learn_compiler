# Research: sources/rust/tests/ui/cmse-nonsecure/cmse-nonsecure-entry/via-registers.rs

## Purpose
This source is a focused Rust UI regression for ARM CMSE nonsecure-entry ABI checking. It targets via registers, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `inputs1`, `inputs2`, `inputs3`, `inputs4`, `inputs5`, `inputs6`, `inputs7`, `inputs8`, `inputs9`, `outputs1`, `outputs2`, `outputs3`, plus 6 more. Types/traits: `ReprTransparentStruct`, `ReprTransparentEnumU64`, `U32Compound`. Compiler-facing constructs include `CMSE ABI attributes`, `extern ABI validation`, `target-gated diagnostics`. Extern ABIs present: `cmse-nonsecure-entry`. Enabled unstable features: `cmse_nonsecure_entry`, `no_core`, `lang_items`.

## Control Flow
The test enters through `inputs1`; then declares CMSE ABI functions and validates target/ABI restrictions during type checking and codegen setup; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Imports: `minicore::*`. External crates: `minicore`. Feature gates: `cmse_nonsecure_entry`, `no_core`, `lang_items`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for ARM CMSE nonsecure-entry ABI checking. Compiletest directives steer the harness with `build-pass`, `compile-flags: --target thumbv8m.main-none-eabi --crate-type lib`, `needs-llvm-components: arm`, `ignore-backends: gcc`. CMSE integration checks target ABI recognition, function attribute lowering, and TrustZone-specific calling convention rules.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. CMSE tests require the intended ARM TrustZone target behavior; host/target gating changes can mask or expose different diagnostics.

## Test/Build Signals
`build-pass` indicates successful compilation/codegen is required, not just type checking. Compile flags from directives are `compile-flags: --target thumbv8m.main-none-eabi --crate-type lib`.
