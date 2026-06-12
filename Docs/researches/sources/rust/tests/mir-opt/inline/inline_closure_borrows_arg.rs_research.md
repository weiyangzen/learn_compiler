# Research: sources/rust/tests/mir-opt/inline/inline_closure_borrows_arg.rs

## Purpose
This MIR test exercises MIR inlining behavior and call-site rewriting for `inline closure borrows arg` and anchors expected MIR changes through 1 emitted MIR target(s).
The file has 20 source line(s), with about 10 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `main`, `foo`; macros/calls of interest `println`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
Control flow is primarily straight-line calls among 2 functions, designed to make the optimizer transformation easy to isolate.
Representative emitted targets: `EMIT_MIR inline_closure_borrows_arg.foo.Inline.after.mir`.
Representative assertions: `CHECK-LABEL: fn foo(`; `CHECK: (inlined foo::<T>::{closure#0})`.

## Dependencies
- compile flags: `compile-flags: -Z span_free_formats -Zunsound-mir-opts`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- generic substitution and monomorphization can change MIR shape.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `compile-flags: -Z span_free_formats -Zunsound-mir-opts`.
- 1 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 2 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
