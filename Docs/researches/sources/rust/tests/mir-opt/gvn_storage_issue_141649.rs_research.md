# Research: sources/rust/tests/mir-opt/gvn_storage_issue_141649.rs

## Purpose
This MIR test exercises global value numbering and copy/value reuse in MIR for `gvn storage issue 141649` and anchors expected MIR changes through 3 emitted MIR target(s).
The file has 83 source line(s), with about 53 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `f`, `f_borrowed`, `f_dead`; macros/calls of interest `mir`.
- structs `S`.
- Language gates are part of the API surface under test: `custom_mir`, `core_intrinsics`.

## Control Flow
Control flow is primarily straight-line calls among 3 functions, designed to make the optimizer transformation easy to isolate.
Representative emitted targets: `EMIT_MIR gvn_storage_issue_141649.f.GVN.diff`; `EMIT_MIR gvn_storage_issue_141649.f_borrowed.GVN.diff`; `EMIT_MIR gvn_storage_issue_141649.f_dead.GVN.diff`.
Representative assertions: `CHECK-LABEL: fn f(`; `CHECK: StorageLive(_2);`; `CHECK: StorageLive(_3);`; `CHECK: _3 = copy _2;`; `CHECK: StorageDead(_3);`; plus 12 more.

## Dependencies
- import statements: `use std::intrinsics::mir::*`.
- feature gates: `custom_mir`, `core_intrinsics`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: GVN`.

## Risks
- storage-live/dead placement is sensitive to local lifetime analysis.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: GVN`.
- 3 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 17 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
