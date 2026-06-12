# Research: sources/rust/tests/mir-opt/gvn_overlapping.rs

## Purpose
This MIR test exercises global value numbering and copy/value reuse in MIR for `gvn overlapping` and anchors expected MIR changes through 4 emitted MIR target(s).
The file has 92 source line(s), with about 66 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `overlapping`, `stable_projection`, `fields`, `copy_overlapping`, `main`; macros/calls of interest `mir`, `place`.
- enums `Adt`.
- Language gates are part of the API surface under test: `custom_mir`, `core_intrinsics`.

## Control Flow
The source creates conditional branch so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR gvn_overlapping.overlapping.GVN.diff`; `EMIT_MIR gvn_overlapping.stable_projection.GVN.diff`; `EMIT_MIR gvn_overlapping.fields.GVN.diff`; `EMIT_MIR gvn_overlapping.copy_overlapping.GVN.diff`.
Representative assertions: `CHECK-LABEL: fn overlapping(`; `CHECK: let mut [[PTR:.*]]: &mut Adt;`; `CHECK: (*[[PTR]]) = Adt::Some(copy {{.*}});`; `CHECK-LABEL: fn stable_projection(`; `CHECK: let mut _2: &Adt;`; plus 5 more.

## Dependencies
- import statements: `use std::intrinsics::mir::*`.
- feature gates: `custom_mir`, `core_intrinsics`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: GVN`.

## Risks
- uninhabited type handling can make blocks unreachable.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: GVN`.
- 4 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 10 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
