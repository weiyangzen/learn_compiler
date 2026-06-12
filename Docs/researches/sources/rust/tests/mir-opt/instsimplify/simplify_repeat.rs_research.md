# Research: sources/rust/tests/mir-opt/instsimplify/simplify_repeat.rs

## Purpose
This MIR test exercises MIR instruction simplification for `simplify repeat` and anchors expected MIR changes through 1 emitted MIR target(s).
The file has 20 source line(s), with about 6 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `repeat_once_to_aggregate`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
Control flow is intentionally small and mostly straight-line, making the expected MIR or pretty output attributable to the focused construct.
Representative emitted targets: `EMIT_MIR simplify_repeat.repeat_once_to_aggregate.InstSimplify-after-simplifycfg.diff`.
Representative assertions: `CHECK-LABEL: fn repeat_once_to_aggregate(`; `CHECK: debug other => [[OTHER:_[0-9]+]]`; `CHECK-NOT: [move {{_[0-9]+}}; 1]`; `CHECK: [[OTHER]] = [move {{_[0-9]+}}];`; `CHECK-NOT: [move {{_[0-9]+}}; 1]`; plus 2 more.

## Dependencies
- compile flags: `compile-flags: -C panic=abort`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: InstSimplify-after-simplifycfg`.

## Risks
- generic substitution and monomorphization can change MIR shape.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `test-mir-pass: InstSimplify-after-simplifycfg`, `compile-flags: -C panic=abort`.
- 1 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 7 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
