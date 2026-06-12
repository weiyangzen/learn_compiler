# Research: sources/rust/tests/mir-opt/gvn_loop.rs

## Purpose
This MIR test exercises global value numbering and copy/value reuse in MIR for `gvn loop` and anchors expected MIR changes through 1 emitted MIR target(s).
The file has 40 source line(s), with about 24 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `loop_deref_mut`, `get`.
- enums `Value`.
- Language gates are part of the API surface under test: `core_intrinsics`, `rustc_attrs`.

## Control Flow
The source creates conditional branch, loop, unsafe block or unsafe item, early return so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR gvn_loop.loop_deref_mut.GVN.diff`.
Representative assertions: `CHECK-LABEL: fn loop_deref_mut(`; `CHECK: [[VAL_REF:_.*]] = get::<Value>(`; `CHECK: [[V:_.*]] = copy (((*[[VAL_REF]]) as V0).0: i32);`; `CHECK-NOT: copy (*[[VAL_REF]]);`; `CHECK: [[RET:_*]] = Value::V0(copy [[V]]);`; plus 2 more.

## Dependencies
- feature gates: `core_intrinsics`, `rustc_attrs`.
- compile flags: `compile-flags: -Zdump-mir-exclude-alloc-bytes -Zmir-enable-passes=+ReferencePropagation`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: GVN`.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- generic substitution and monomorphization can change MIR shape.
- uninhabited type handling can make blocks unreachable.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `test-mir-pass: GVN`, `compile-flags: -Zdump-mir-exclude-alloc-bytes -Zmir-enable-passes=+ReferencePropagation`.
- 1 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 7 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
