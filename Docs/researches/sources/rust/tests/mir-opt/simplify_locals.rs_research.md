# Research: sources/rust/tests/mir-opt/simplify_locals.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around simplify locals for `simplify locals` and anchors expected MIR changes through 9 emitted MIR target(s).
The file has 82 source line(s), with about 49 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `c`, `d1`, `d2`, `r`, `t1`, `t2`, `t3`, `t4`, `expose_provenance`, `main`.
- enums `E`.
- Language gates are part of the API surface under test: `thread_local`.

## Control Flow
The source creates unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR simplify_locals.c.SimplifyLocals-before-const-prop.diff`; `EMIT_MIR simplify_locals.d1.SimplifyLocals-before-const-prop.diff`; `EMIT_MIR simplify_locals.d2.SimplifyLocals-before-const-prop.diff`; `EMIT_MIR simplify_locals.r.SimplifyLocals-before-const-prop.diff`; `EMIT_MIR simplify_locals.t1.SimplifyLocals-before-const-prop.diff`; plus 4 more.

## Dependencies
- feature gates: `thread_local`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: SimplifyLocals-before-const-prop`.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- uninhabited type handling can make blocks unreachable.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `skip-filecheck`, `test-mir-pass: SimplifyLocals-before-const-prop`.
- 9 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
