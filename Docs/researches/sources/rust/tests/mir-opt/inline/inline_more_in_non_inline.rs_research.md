# Research: sources/rust/tests/mir-opt/inline/inline_more_in_non_inline.rs

## Purpose
This MIR test exercises MIR inlining behavior and call-site rewriting for `inline more in non inline` and anchors expected MIR changes through 4 emitted MIR target(s).
The file has 46 source line(s), with about 22 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `other_thing`, `call_twice`, `monomorphic_not_inline`, `marked_inline_direct`, `marked_inline_indirect`.
- type aliases `lib`.

## Control Flow
The source creates unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR inline_more_in_non_inline.monomorphic_not_inline.Inline.after.mir`; `EMIT_MIR inline_more_in_non_inline.marked_inline_direct.Inline.after.mir`; `EMIT_MIR inline_more_in_non_inline.marked_inline_indirect.Inline.after.mir`.
Representative assertions: `CHECK-LABEL: monomorphic_not_inline`; `CHECK: other_thing`; `CHECK: other_thing`; `CHECK-LABEL: marked_inline_direct`; `CHECK-NOT: other_thing`; plus 6 more.

## Dependencies
- compile flags: `compile-flags: -O --crate-type lib`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `compile-flags: -O --crate-type lib`.
- 4 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 11 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
