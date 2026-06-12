# Research: sources/rust/tests/mir-opt/inline/inline_options.rs

## Purpose
This MIR test exercises MIR inlining behavior and call-site rewriting for `inline options` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 31 source line(s), with about 17 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `main`, `not_inlined`, `inlined`, `g`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
Control flow is primarily straight-line calls among 4 functions, designed to make the optimizer transformation easy to isolate.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR inline_options.main.Inline.after.mir`.
Representative assertions: `CHECK-LABEL: fn main(`; `CHECK-NOT: (inlined not_inlined)`; `CHECK: (inlined inlined::<u32>)`.

## Dependencies
- compile flags: `compile-flags: -Zinline-mir-threshold=90`; `compile-flags: -Zinline-mir-hint-threshold=50`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- generic substitution and monomorphization can change MIR shape.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `compile-flags: -Zinline-mir-threshold=90`, `compile-flags: -Zinline-mir-hint-threshold=50`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 3 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
