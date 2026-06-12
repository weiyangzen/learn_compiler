# Research: sources/rust/tests/mir-opt/gvn_storage_twice.rs

## Purpose
This MIR test exercises global value numbering and copy/value reuse in MIR for `gvn storage twice` and anchors expected MIR changes through 3 emitted MIR target(s).
The file has 73 source line(s), with about 42 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `repeat_local`, `repeat_local_dead`, `repeat_local_dead_live`, `opaque`; macros/calls of interest `mir`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `custom_mir`, `core_intrinsics`.

## Control Flow
The source creates conditional branch so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR gvn_storage_twice.repeat_local.GVN.diff`; `EMIT_MIR gvn_storage_twice.repeat_local_dead.GVN.diff`; `EMIT_MIR gvn_storage_twice.repeat_local_dead_live.GVN.diff`.
Representative assertions: `CHECK-LABEL: fn repeat_local(`; `CHECK: _0 = copy _3;`; `CHECK-LABEL: fn repeat_local_dead(`; `CHECK-NOT: StorageDead(_3);`; `CHECK: _0 = copy _3;`; plus 4 more.

## Dependencies
- import statements: `use std::intrinsics::mir::*`.
- feature gates: `custom_mir`, `core_intrinsics`.
- compile flags: `compile-flags: -Zlint-mir=false`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: GVN`.

## Risks
- generic substitution and monomorphization can change MIR shape.
- storage-live/dead placement is sensitive to local lifetime analysis.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `test-mir-pass: GVN`, `compile-flags: -Zlint-mir=false`.
- 3 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 9 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
