# Research: sources/rust/tests/mir-opt/sroa/structs.rs

## Purpose
This MIR test exercises scalar replacement of aggregates for `structs` and anchors expected MIR changes through 9 emitted MIR target(s).
The file has 236 source line(s), with about 85 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `drop`, `dropping`, `enums`, `structs`, `unions`, `flat`, `g`, `f`, `escaping`, `copies`, `ref_copies`, `constant`, plus 1 more; impl blocks for `Drop for Tag `; macros/calls of interest `println`.
- structs `Tag`, `S`, `U`, `Foo`, `are`, `Escaping`.

## Control Flow
The source creates conditional branch, for loop, unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR structs.dropping.ScalarReplacementOfAggregates.diff`; `EMIT_MIR structs.enums.ScalarReplacementOfAggregates.diff`; `EMIT_MIR structs.structs.ScalarReplacementOfAggregates.diff`; `EMIT_MIR structs.unions.ScalarReplacementOfAggregates.diff`; `EMIT_MIR structs.flat.ScalarReplacementOfAggregates.diff`; plus 4 more.
Representative assertions: `CHECK-LABEL: fn dropping(`; `CHECK: [[aggregate:_[0-9]+]]: S;`; `CHECK: bb0: {`; `CHECK: [[aggregate]] = S`; `CHECK-LABEL: fn enums(`; plus 78 more.

## Dependencies
- compile flags: `compile-flags: -Cpanic=abort`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: ScalarReplacementOfAggregates`.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- drop elaboration and unwind paths can change block structure.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 3 compiletest directive(s), including `test-mir-pass: ScalarReplacementOfAggregates`, `compile-flags: -Cpanic=abort`, `no-prefer-dynamic`.
- 9 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 83 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
