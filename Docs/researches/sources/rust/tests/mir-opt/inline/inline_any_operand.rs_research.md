# Research: sources/rust/tests/mir-opt/inline/inline_any_operand.rs

## Purpose
This MIR test exercises MIR inlining behavior and call-site rewriting for `inline any operand` and anchors expected MIR changes through 1 emitted MIR target(s).
The file has 20 source line(s), with about 11 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `main`, `bar`, `foo`; macros/calls of interest `println`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
The source creates for loop so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR inline_any_operand.bar.Inline.after.mir`.
Representative assertions: `CHECK-LABEL: fn bar(`; `CHECK: (inlined foo)`.

## Dependencies
- compile flags: `compile-flags: -Z span_free_formats -C debuginfo=full`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `compile-flags: -Z span_free_formats -C debuginfo=full`.
- 1 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 2 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
