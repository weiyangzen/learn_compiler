# Research: sources/rust/tests/mir-opt/gvn_copy_constant_projection.rs

## Purpose
This MIR test exercises global value numbering and copy/value reuse in MIR for `gvn copy constant projection` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 18 source line(s), with about 7 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `compare_constant_index`, `main`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
Control flow is primarily straight-line calls among 2 functions, designed to make the optimizer transformation easy to isolate.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR gvn_copy_constant_projection.compare_constant_index.GVN.diff`.
Representative assertions: `CHECK-LABEL: fn compare_constant_index(`; `CHECK-NOT: (*{{_.*}});`; `CHECK: [[lhs:_.*]] = copy _1[0 of 1];`; `CHECK-NOT: (*{{_.*}});`; `CHECK: [[rhs:_.*]] = copy _2[0 of 1];`; plus 1 more.

## Dependencies
- import statements: `use std::cmp::Ordering`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- expected MIR output is tightly coupled to optimizer pass ordering and textual diff stability.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 6 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
