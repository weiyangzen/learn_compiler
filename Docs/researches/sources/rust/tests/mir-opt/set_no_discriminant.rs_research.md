# Research: sources/rust/tests/mir-opt/set_no_discriminant.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around set no discriminant for `set no discriminant` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 81 source line(s), with about 59 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `f`, `generic`, `main`; macros/calls of interest `mir`, `assert_eq`.
- enums `E`.
- Language gates are part of the API surface under test: `custom_mir`.

## Control Flow
The source creates match dispatch, conditional branch so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR set_no_discriminant.f.JumpThreading.diff`; `EMIT_MIR set_no_discriminant.generic.JumpThreading.diff`.
Representative assertions: `CHECK-LABEL: fn f(`; `CHECK-NOT: switchInt`; `CHECK: goto`; `CHECK-NOT: switchInt`; `CHECK-LABEL: fn generic(`; plus 4 more.

## Dependencies
- import statements: `use std::intrinsics::mir::*`.
- feature gates: `custom_mir`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: JumpThreading`.

## Risks
- generic substitution and monomorphization can change MIR shape.
- uninhabited type handling can make blocks unreachable.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: JumpThreading`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 9 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
