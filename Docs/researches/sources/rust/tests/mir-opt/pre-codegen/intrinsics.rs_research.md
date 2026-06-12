# Research: sources/rust/tests/mir-opt/pre-codegen/intrinsics.rs

## Purpose
This MIR test exercises runtime-optimized MIR before code generation for `intrinsics` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 33 source line(s), with about 20 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `f_unit`, `f_u64`, `f_dispatch`, `f_zst`, `f_non_zst`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `core_intrinsics`.

## Control Flow
The source creates conditional branch, for loop so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR intrinsics.f_unit.runtime-optimized.after.mir`; `EMIT_MIR intrinsics.f_u64.runtime-optimized.after.mir`.

## Dependencies
- feature gates: `core_intrinsics`.
- compile flags: `compile-flags: -O -C debuginfo=0 -Zmir-opt-level=2`; `compile-flags: -Cpanic=abort`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- The emitted target is runtime-optimized MIR, so it validates the composed optimization pipeline rather than one isolated pass.

## Risks
- generic substitution and monomorphization can change MIR shape.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 3 compiletest directive(s), including `skip-filecheck`, `compile-flags: -O -C debuginfo=0 -Zmir-opt-level=2`, `compile-flags: -Cpanic=abort`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
