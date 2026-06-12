# Research: sources/rust/tests/mir-opt/pre-codegen/two_unwrap_unchecked.rs

## Purpose
This MIR test exercises runtime-optimized MIR before code generation for `two unwrap unchecked` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 15 source line(s), with about 6 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `two_unwrap_unchecked`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
The source creates unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR two_unwrap_unchecked.two_unwrap_unchecked.GVN.diff`; `EMIT_MIR two_unwrap_unchecked.two_unwrap_unchecked.runtime-optimized.after.mir`.
Representative assertions: `CHECK-LABEL: fn two_unwrap_unchecked(`; `CHECK: [[DEREF_V:_.*]] = copy (*_1);`; `CHECK: [[V1V2:_.*]] = copy (([[DEREF_V]] as Some).0: i32);`; `CHECK: _0 = Add(copy [[V1V2]], copy [[V1V2]]);`.

## Dependencies
- compile flags: `compile-flags: -O`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- The emitted target is runtime-optimized MIR, so it validates the composed optimization pipeline rather than one isolated pass.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- unchecked operations rely on optimizer assumptions without adding observable UB.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `compile-flags: -O`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 4 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
