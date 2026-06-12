# Research: sources/rust/tests/ui/cmse-nonsecure/cmse-nonsecure-entry/c-variadic.rs

## Purpose
This source is a focused Rust UI regression for ARM CMSE nonsecure-entry ABI checking. It targets c variadic, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `c_variadic`, `async_and_c_variadic`, `async_is_not_allowed`, `get_context`. Types/traits: `VaList`, `ResumeTy`, `Future`, `AsyncDrop`, `Poll`, `Context`, `Pin`, `Output`. Compiler-facing constructs include `CMSE ABI attributes`, `extern ABI validation`, `target-gated diagnostics`. Extern ABIs present: `cmse-nonsecure-entry`. Enabled unstable features: `cmse_nonsecure_entry`, `c_variadic`, `no_core`, `lang_items`.

## Control Flow
The test enters through `c_variadic`; then declares CMSE ABI functions and validates target/ABI restrictions during type checking and codegen setup; then expects 4 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `minicore::*`. External crates: `minicore`. Feature gates: `cmse_nonsecure_entry`, `c_variadic`, `no_core`, `lang_items`. Unsafe-sensitive code appears 4 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for ARM CMSE nonsecure-entry ABI checking. Compiletest directives steer the harness with `edition: 2018`, `compile-flags: --target thumbv8m.main-none-eabi --crate-type lib`, `needs-llvm-components: arm`, `ignore-backends: gcc`. CMSE integration checks target ABI recognition, function attribute lowering, and TrustZone-specific calling convention rules.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. CMSE tests require the intended ARM TrustZone target behavior; host/target gating changes can mask or expose different diagnostics.

## Test/Build Signals
Compile flags from directives are `compile-flags: --target thumbv8m.main-none-eabi --crate-type lib`. Inline annotations request 4 error(s), 0 warning(s), and 0 note/help marker(s).
