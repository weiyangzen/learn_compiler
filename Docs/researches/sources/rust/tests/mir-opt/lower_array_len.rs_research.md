# Research: sources/rust/tests/mir-opt/lower_array_len.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around lower array len for `lower array len` and anchors expected MIR changes through 7 emitted MIR target(s).
The file has 71 source line(s), with about 36 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `array_bound`, `array_bound_mut`, `array_len`, `array_len_by_value`, `array_len_reborrow`, `array_len_raw`, `main`; macros/calls of interest `addr_of`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
The source creates conditional branch, unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR lower_array_len.array_bound.GVN.diff`; `EMIT_MIR lower_array_len.array_bound_mut.GVN.diff`; `EMIT_MIR lower_array_len.array_len.GVN.diff`; `EMIT_MIR lower_array_len.array_len_by_value.GVN.diff`; plus 2 more.
Representative assertions: `CHECK-LABEL: fn array_bound(`; `CHECK-NOT: Lt`; `CHECK: Lt(copy _1, const N);`; `CHECK-NOT: Lt`; `CHECK-LABEL: fn array_bound_mut(`; plus 13 more.

## Dependencies
- compile flags: `compile-flags: -Zmir-enable-passes=+LowerSliceLenCalls`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: GVN`.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `test-mir-pass: GVN`, `compile-flags: -Zmir-enable-passes=+LowerSliceLenCalls`.
- 7 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 18 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
