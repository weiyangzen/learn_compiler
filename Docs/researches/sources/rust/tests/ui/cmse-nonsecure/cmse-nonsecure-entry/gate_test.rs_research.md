# Research: sources/rust/tests/ui/cmse-nonsecure/cmse-nonsecure-entry/gate_test.rs

## Purpose
This source is a focused Rust UI regression for ARM CMSE nonsecure-entry ABI checking. It targets gate test, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `entry_function`, `main`. Compiler-facing constructs include `CMSE ABI attributes`, `extern ABI validation`. Extern ABIs present: `cmse-nonsecure-entry`.

## Control Flow
The test enters through `main`; then declares CMSE ABI functions and validates target/ABI restrictions during type checking and codegen setup; then expects 2 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for ARM CMSE nonsecure-entry ABI checking. CMSE integration checks target ABI recognition, function attribute lowering, and TrustZone-specific calling convention rules.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. CMSE tests require the intended ARM TrustZone target behavior; host/target gating changes can mask or expose different diagnostics.

## Test/Build Signals
Inline annotations request 2 error(s), 0 warning(s), and 0 note/help marker(s).
