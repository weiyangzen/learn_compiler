# Research: sources/rust/tests/mir-opt/instsimplify/intrinsic_asserts.rs

## Purpose
This MIR test exercises MIR instruction simplification for `intrinsic asserts` and anchors expected MIR changes through 4 emitted MIR target(s).
The file has 50 source line(s), with about 21 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `removable`, `panics`, `generic`, `generic_ref`.
- enums `Never`.
- Language gates are part of the API surface under test: `core_intrinsics`.

## Control Flow
Control flow is primarily straight-line calls among 4 functions, designed to make the optimizer transformation easy to isolate.
Representative emitted targets: `EMIT_MIR intrinsic_asserts.removable.InstSimplify-after-simplifycfg.diff`; `EMIT_MIR intrinsic_asserts.panics.InstSimplify-after-simplifycfg.diff`; `EMIT_MIR intrinsic_asserts.generic.InstSimplify-after-simplifycfg.diff`; `EMIT_MIR intrinsic_asserts.generic_ref.InstSimplify-after-simplifycfg.diff`.
Representative assertions: `CHECK-LABEL: fn removable(`; `CHECK-NOT: assert_inhabited`; `CHECK-NOT: assert_zero_valid`; `CHECK-NOT: assert_mem_uninitialized_valid`; `CHECK-LABEL: fn panics(`; plus 9 more.

## Dependencies
- feature gates: `core_intrinsics`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: InstSimplify-after-simplifycfg`.

## Risks
- generic substitution and monomorphization can change MIR shape.
- uninhabited type handling can make blocks unreachable.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: InstSimplify-after-simplifycfg`.
- 4 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 14 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
