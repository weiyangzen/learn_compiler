# Research: sources/rust/tests/mir-opt/inline/unchecked_shifts.rs

## Purpose
This MIR test exercises MIR inlining behavior and call-site rewriting for `unchecked shifts` and anchors expected MIR changes through 5 emitted MIR target(s).
The file has 23 source line(s), with about 7 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `unchecked_shl_unsigned_smaller`, `unchecked_shr_signed_bigger`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
The source creates unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR unchecked_shifts.unchecked_shl_unsigned_smaller.Inline.diff`; `EMIT_MIR unchecked_shifts.unchecked_shl_unsigned_smaller.runtime-optimized.after.mir`; `EMIT_MIR unchecked_shifts.unchecked_shr_signed_bigger.Inline.diff`; `EMIT_MIR unchecked_shifts.unchecked_shr_signed_bigger.runtime-optimized.after.mir`.
Representative assertions: `CHECK-LABEL: fn unchecked_shl_unsigned_smaller(`; `CHECK: (inlined #[track_caller] core::num::<impl u16>::unchecked_shl)`; `CHECK-LABEL: fn unchecked_shr_signed_bigger(`; `CHECK: (inlined #[track_caller] core::num::<impl i64>::unchecked_shr)`.

## Dependencies
- compile flags: `compile-flags: -Zmir-opt-level=2 -Zinline-mir`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- The emitted target is runtime-optimized MIR, so it validates the composed optimization pipeline rather than one isolated pass.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `compile-flags: -Zmir-opt-level=2 -Zinline-mir`.
- 5 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 4 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
