# Research: sources/rust/tests/mir-opt/instsimplify/duplicate_switch_targets.rs

## Purpose
This MIR test exercises MIR instruction simplification for `duplicate switch targets` and anchors expected MIR changes through 1 emitted MIR target(s).
The file has 29 source line(s), with about 22 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `assert_zero`; macros/calls of interest `mir`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `custom_mir`, `core_intrinsics`.

## Control Flow
The source creates match dispatch, unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR duplicate_switch_targets.assert_zero.InstSimplify-after-simplifycfg.diff`.
Representative assertions: `CHECK-LABEL: fn assert_zero(`; `CHECK: switchInt({{.*}}) -> [0: {{bb.*}}, otherwise: {{bb.*}}]`.

## Dependencies
- import statements: `use std::intrinsics::mir::*`.
- feature gates: `custom_mir`, `core_intrinsics`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: InstSimplify-after-simplifycfg`.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: InstSimplify-after-simplifycfg`.
- 1 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 2 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
