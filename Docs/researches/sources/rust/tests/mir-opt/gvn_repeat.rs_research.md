# Research: sources/rust/tests/mir-opt/gvn_repeat.rs

## Purpose
This MIR test exercises global value numbering and copy/value reuse in MIR for `gvn repeat` and anchors expected MIR changes through 3 emitted MIR target(s).
The file has 68 source line(s), with about 47 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `index_place`, `repeat_place`, `repeat_local`, `main`; macros/calls of interest `mir`, `assert_eq`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `custom_mir`, `core_intrinsics`.

## Control Flow
Control flow is primarily straight-line calls among 4 functions, designed to make the optimizer transformation easy to isolate.
Representative emitted targets: `EMIT_MIR gvn_repeat.index_place.GVN.diff`; `EMIT_MIR gvn_repeat.repeat_place.GVN.diff`; `EMIT_MIR gvn_repeat.repeat_local.GVN.diff`.
Representative assertions: `CHECK-LABEL: fn index_place(`; `CHECK: let mut [[ELEM:.*]]: &i32;`; `CHECK: _0 = copy (*[[ELEM]])`; `CHECK-LABEL: fn repeat_place(`; `CHECK: let mut [[ELEM:.*]]: &i32;`; plus 4 more.

## Dependencies
- import statements: `use std::intrinsics::mir::*`.
- feature gates: `custom_mir`, `core_intrinsics`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: GVN`.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: GVN`.
- 3 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 9 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
