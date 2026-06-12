# Research: sources/rust/tests/mir-opt/simplify_aggregate_to_copy_miscompile.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around simplify aggregate to copy miscompile for `simplify aggregate to copy miscompile` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 61 source line(s), with about 36 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `foo`, `set_discriminant`, `get`; macros/calls of interest `mir`.
- enums `Value`.
- Language gates are part of the API surface under test: `core_intrinsics`, `custom_mir`, `rustc_attrs`.

## Control Flow
The source creates conditional branch, for loop, unsafe block or unsafe item, early return so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR simplify_aggregate_to_copy_miscompile.foo.GVN.diff`; `EMIT_MIR simplify_aggregate_to_copy_miscompile.set_discriminant.GVN.diff`.
Representative assertions: `CHECK-LABEL: fn foo(`; `CHECK-SAME: [[v:_.*]]: &mut Option<i32>`; `CHECK: [[v_alias_1:_.*]] = &(*_1)`; `CHECK-NEXT: [[v_alias_2:_.*]] = get::<Option<i32>>(move [[v_alias_1]])`; `CHECK: (*[[v]]) = const Option::<i32>::None;`; plus 4 more.

## Dependencies
- import statements: `use std::intrinsics::mir::*`.
- feature gates: `core_intrinsics`, `custom_mir`, `rustc_attrs`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: GVN`.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- generic substitution and monomorphization can change MIR shape.
- uninhabited type handling can make blocks unreachable.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: GVN`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 9 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
