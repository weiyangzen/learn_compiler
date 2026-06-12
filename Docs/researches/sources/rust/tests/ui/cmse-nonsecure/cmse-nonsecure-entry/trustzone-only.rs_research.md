# Research: sources/rust/tests/ui/cmse-nonsecure/cmse-nonsecure-entry/trustzone-only.rs

## Purpose
This source is a focused Rust UI regression for ARM CMSE nonsecure-entry ABI checking. It targets trustzone only, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `entry_function`, `main`. Compiler-facing constructs include `CMSE ABI attributes`, `extern ABI validation`, `target-gated diagnostics`. Extern ABIs present: `cmse-nonsecure-entry`. Enabled unstable features: `no_core`, `lang_items`, `rustc_attrs`, `cmse_nonsecure_entry`.

## Control Flow
The test enters through `main`; then declares CMSE ABI functions and validates target/ABI restrictions during type checking and codegen setup; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `minicore::*`. External crates: `minicore`. Feature gates: `no_core`, `lang_items`, `rustc_attrs`, `cmse_nonsecure_entry`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for ARM CMSE nonsecure-entry ABI checking. Compiletest directives steer the harness with `revisions: x86 aarch64 thumb7`, `[x86] compile-flags: --target x86_64-unknown-linux-gnu`, `[x86] needs-llvm-components: x86`, `[aarch64] compile-flags: --target aarch64-unknown-linux-gnu`, `[aarch64] needs-llvm-components: aarch64`, `[thumb7] compile-flags: --target thumbv7em-none-eabi`, `[thumb7] needs-llvm-components: arm`, `ignore-backends: gcc`. CMSE integration checks target ABI recognition, function attribute lowering, and TrustZone-specific calling convention rules.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. CMSE tests require the intended ARM TrustZone target behavior; host/target gating changes can mask or expose different diagnostics.

## Test/Build Signals
Compile flags from directives are `[x86] compile-flags: --target x86_64-unknown-linux-gnu`, `[aarch64] compile-flags: --target aarch64-unknown-linux-gnu`, `[thumb7] compile-flags: --target thumbv7em-none-eabi`. Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
