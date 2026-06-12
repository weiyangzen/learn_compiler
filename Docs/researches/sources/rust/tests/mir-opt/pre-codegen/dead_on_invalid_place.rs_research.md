# Research: sources/rust/tests/mir-opt/pre-codegen/dead_on_invalid_place.rs

## Purpose
This MIR test exercises runtime-optimized MIR before code generation for `dead on invalid place` and anchors expected MIR changes through 1 emitted MIR target(s).
The file has 27 source line(s), with about 17 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `invalid_place`; macros/calls of interest `mir`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `core_intrinsics`, `custom_mir`.

## Control Flow
The source creates try/operator propagation so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR dead_on_invalid_place.invalid_place.runtime-optimized.after.mir`.
Representative assertions: `CHECK-LABEL: fn invalid_place`; `CHECK: debug c1_ref => [[c1_ref:_[0-9]+]];`; `CHECK: bb0: {`; `CHECK-NEXT: DBG: [[c1_ref]] = &?`; `CHECK-NEXT: _0 = copy _1;`; plus 1 more.

## Dependencies
- import statements: `use std::intrinsics::mir::*`.
- feature gates: `core_intrinsics`, `custom_mir`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- The emitted target is runtime-optimized MIR, so it validates the composed optimization pipeline rather than one isolated pass.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 6 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
