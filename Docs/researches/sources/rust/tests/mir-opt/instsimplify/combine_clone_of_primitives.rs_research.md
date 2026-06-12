# Research: sources/rust/tests/mir-opt/instsimplify/combine_clone_of_primitives.rs

## Purpose
This MIR test exercises MIR instruction simplification for `combine clone of primitives` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 24 source line(s), with about 13 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `main`; macros/calls of interest `assert_eq`.
- structs `MyThing`.

## Control Flow
Control flow is intentionally small and mostly straight-line, making the expected MIR or pretty output attributable to the focused construct.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR combine_clone_of_primitives.{impl#0}-clone.InstSimplify-after-simplifycfg.diff`.
Representative assertions: `CHECK-LABEL: ::clone(`; `CHECK: <T as Clone>::clone(`; `CHECK-NOT: <u64 as Clone>::clone(`; `CHECK-NOT: <[f32; 3] as Clone>::clone(`.

## Dependencies
- depends only on the Rust standard/prelude surface plus the compiletest harness directives in the file.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: InstSimplify-after-simplifycfg`.

## Risks
- generic substitution and monomorphization can change MIR shape.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: InstSimplify-after-simplifycfg`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 4 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
