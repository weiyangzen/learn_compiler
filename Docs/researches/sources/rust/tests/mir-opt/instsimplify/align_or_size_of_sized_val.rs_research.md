# Research: sources/rust/tests/mir-opt/instsimplify/align_or_size_of_sized_val.rs

## Purpose
This MIR test exercises MIR instruction simplification for `align or size of sized val` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 19 source line(s), with about 8 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `align_of_val_sized`, `size_of_val_sized`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `core_intrinsics`.

## Control Flow
The source creates unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR align_or_size_of_sized_val.align_of_val_sized.InstSimplify-after-simplifycfg.diff`; `EMIT_MIR align_or_size_of_sized_val.size_of_val_sized.InstSimplify-after-simplifycfg.diff`.
Representative assertions: `CHECK-LABEL: fn align_of_val_sized`; `CHECK: _0 = const <T as std::mem::SizedTypeProperties>::ALIGN;`; `CHECK-LABEL: fn size_of_val_sized`; `CHECK: _0 = const <T as std::mem::SizedTypeProperties>::SIZE;`.

## Dependencies
- feature gates: `core_intrinsics`.
- platform/test constraints: `needs-unwind`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: InstSimplify-after-simplifycfg`.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- generic substitution and monomorphization can change MIR shape.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `test-mir-pass: InstSimplify-after-simplifycfg`, `needs-unwind`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 4 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
