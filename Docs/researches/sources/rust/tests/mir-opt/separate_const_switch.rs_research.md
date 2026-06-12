# Research: sources/rust/tests/mir-opt/separate_const_switch.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around separate const switch for `separate const switch` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 33 source line(s), with about 20 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `too_complex`, `identity`, `main`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `try_trait_v2`.

## Control Flow
The source creates match dispatch, try/operator propagation so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR separate_const_switch.too_complex.JumpThreading.diff`; `EMIT_MIR separate_const_switch.identity.JumpThreading.diff`.

## Dependencies
- import statements: `use std::ops::ControlFlow`.
- feature gates: `try_trait_v2`.
- compile flags: `compile-flags: -Zunsound-mir-opts`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `skip-filecheck`, `compile-flags: -Zunsound-mir-opts`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
