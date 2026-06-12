# Research: sources/rust/tests/mir-opt/uninhabited_enum.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around uninhabited enum for `uninhabited enum` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 24 source line(s), with about 12 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `process_never`, `process_void`, `main`.
- enums `Void`.
- Language gates are part of the API surface under test: `never_type`.

## Control Flow
The source creates for loop, unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR uninhabited_enum.process_never.SimplifyLocals-final.after.mir`; `EMIT_MIR uninhabited_enum.process_void.SimplifyLocals-final.after.mir`.

## Dependencies
- feature gates: `never_type`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- uninhabited type handling can make blocks unreachable.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `skip-filecheck`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
