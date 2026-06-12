# Research: sources/rust/tests/mir-opt/instsimplify/raw_eq.rs

## Purpose
This MIR test exercises MIR instruction simplification for `raw eq` and anchors expected MIR changes through 1 emitted MIR target(s).
The file has 27 source line(s), with about 16 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `inner_array`; macros/calls of interest `mir`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `core_intrinsics`.

## Control Flow
Control flow is intentionally small and mostly straight-line, making the expected MIR or pretty output attributable to the focused construct.
Representative emitted targets: `EMIT_MIR raw_eq.inner_array.InstSimplify-after-simplifycfg.diff`.
Representative assertions: `CHECK-LABEL: fn inner_array(_1: &&[i32; 2], _2: &&[i32; 2]) -> bool`; `CHECK: [[AREF:_.+]] = copy (*_1);`; `CHECK: [[AINT:_.+]] = copy (*[[AREF]]) as u64 (Transmute);`; `CHECK: [[BREF:_.+]] = copy (*_2);`; `CHECK: [[BINT:_.+]] = copy (*[[BREF]]) as u64 (Transmute);`; plus 1 more.

## Dependencies
- import statements: `use std::intrinsics::mir::*`, `use std::intrinsics::raw_eq`.
- feature gates: `core_intrinsics`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: InstSimplify-after-simplifycfg`.

## Risks
- transmute-based expectations are sensitive to layout and validity rules.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: InstSimplify-after-simplifycfg`.
- 1 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 6 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
