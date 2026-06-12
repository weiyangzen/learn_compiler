# Research: sources/rust/tests/mir-opt/lower_intrinsics.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around lower intrinsics for `lower intrinsics` and anchors expected MIR changes through 25 emitted MIR target(s).
The file has 263 source line(s), with about 125 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `wrapping`, `unchecked`, `forget`, `unreachable`, `non_const`, `transmute_inhabited`, `transmute_uninhabited`, `transmute_ref_dst`, `transmute_to_ref_uninhabited`, `transmute_to_mut_uninhabited`, `transmute_to_box_uninhabited`, `discriminant`, plus 12 more.
- enums `E`, `Never`.
- Language gates are part of the API surface under test: `core_intrinsics`.

## Control Flow
The source creates match dispatch, unsafe block or unsafe item, try/operator propagation so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR lower_intrinsics.wrapping.LowerIntrinsics.diff`; `EMIT_MIR lower_intrinsics.unchecked.LowerIntrinsics.diff`; `EMIT_MIR lower_intrinsics.forget.LowerIntrinsics.diff`; `EMIT_MIR lower_intrinsics.unreachable.LowerIntrinsics.diff`; plus 20 more.
Representative assertions: `CHECK-LABEL: fn wrapping(`; `CHECK: {{_.*}} = Add(`; `CHECK: {{_.*}} = Sub(`; `CHECK: {{_.*}} = Mul(`; `CHECK-LABEL: fn unchecked(`; plus 62 more.

## Dependencies
- import statements: `use std::intrinsics::copy_nonoverlapping`, `use std::intrinsics::aggregate_raw_ptr`, `use std::intrinsics::ptr_metadata`, `use std::intrinsics::slice_get_unchecked`.
- feature gates: `core_intrinsics`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: LowerIntrinsics`.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- transmute-based expectations are sensitive to layout and validity rules.
- generic substitution and monomorphization can change MIR shape.
- drop elaboration and unwind paths can change block structure.
- uninhabited type handling can make blocks unreachable.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: LowerIntrinsics`.
- 25 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 67 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
