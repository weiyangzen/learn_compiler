# Research: sources/rust/tests/mir-opt/gvn_copy_aggregate.rs

## Purpose
This MIR test exercises global value numbering and copy/value reuse in MIR for `gvn copy aggregate` and anchors expected MIR changes through 17 emitted MIR target(s).
The file has 301 source line(s), with about 182 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `all_copy`, `all_copy_mut`, `all_copy_2`, `all_copy_move`, `all_copy_ret_2`, `all_copy_different_type`, `same_type_different_index`, `all_copy_has_changed`, `all_copy_use_changed`, `all_copy_use_changed_2`, `nest_copy`, `enum_identical_variant`, plus 5 more; macros/calls of interest `mir`.
- structs `AllCopy`, `AllCopy2`, `SameType`, `NestCopy`, `Single`, `SingleRef`; enums `Enum1`, `AlwaysSome`.
- Language gates are part of the API surface under test: `core_intrinsics`, `custom_mir`.

## Control Flow
The source creates match dispatch so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR gvn_copy_aggregate.all_copy.GVN.diff`; `EMIT_MIR gvn_copy_aggregate.all_copy_mut.GVN.diff`; `EMIT_MIR gvn_copy_aggregate.all_copy_2.GVN.diff`; `EMIT_MIR gvn_copy_aggregate.all_copy_move.GVN.diff`; `EMIT_MIR gvn_copy_aggregate.all_copy_ret_2.GVN.diff`; plus 12 more.
Representative assertions: `CHECK-LABEL: fn all_copy(`; `CHECK: bb0: {`; `CHECK-NOT: = AllCopy { {{.*}} };`; `CHECK: _0 = copy (*_1);`; `CHECK-LABEL: fn all_copy_mut(`; plus 63 more.

## Dependencies
- import statements: `use std::intrinsics::mir::*`.
- feature gates: `core_intrinsics`, `custom_mir`.
- compile flags: `compile-flags: -Cpanic=abort`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: GVN`.

## Risks
- generic substitution and monomorphization can change MIR shape.
- storage-live/dead placement is sensitive to local lifetime analysis.
- uninhabited type handling can make blocks unreachable.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `test-mir-pass: GVN`, `compile-flags: -Cpanic=abort`.
- 17 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 68 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
