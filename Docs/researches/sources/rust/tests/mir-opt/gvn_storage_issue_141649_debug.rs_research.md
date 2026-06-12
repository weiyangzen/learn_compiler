# Research: sources/rust/tests/mir-opt/gvn_storage_issue_141649_debug.rs

## Purpose
This MIR test exercises global value numbering and copy/value reuse in MIR for `gvn storage issue 141649 debug` and anchors expected MIR changes through 1 emitted MIR target(s).
The file has 31 source line(s), with about 19 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `f`; macros/calls of interest `mir`.
- structs `S`.
- Language gates are part of the API surface under test: `custom_mir`, `core_intrinsics`.

## Control Flow
Control flow is intentionally small and mostly straight-line, making the expected MIR or pretty output attributable to the focused construct.
Representative emitted targets: `EMIT_MIR gvn_storage_issue_141649_debug.f.GVN.diff`.
Representative assertions: `CHECK-LABEL: fn f(`; `CHECK-NOT: StorageLive(_2);`; `CHECK: _3 = copy _2;`; `CHECK-NOT: StorageDead(_2);`.

## Dependencies
- import statements: `use std::intrinsics::mir::*`.
- feature gates: `custom_mir`, `core_intrinsics`.
- compile flags: `compile-flags: -Copt-level=0`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: GVN`.

## Risks
- storage-live/dead placement is sensitive to local lifetime analysis.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `test-mir-pass: GVN`, `compile-flags: -Copt-level=0`.
- 1 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 4 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
