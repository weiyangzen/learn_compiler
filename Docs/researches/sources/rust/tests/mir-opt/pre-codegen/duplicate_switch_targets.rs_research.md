# Research: sources/rust/tests/mir-opt/pre-codegen/duplicate_switch_targets.rs

## Purpose
This MIR test exercises runtime-optimized MIR before code generation for `duplicate switch targets` and anchors expected MIR changes through 1 emitted MIR target(s).
The file has 17 source line(s), with about 11 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `ub_if_b`.
- enums `Thing`.

## Control Flow
The source creates match dispatch, unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR duplicate_switch_targets.ub_if_b.runtime-optimized.after.mir`.

## Dependencies
- compile flags: `compile-flags: -O -Zmir-opt-level=2 -Cdebuginfo=0`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- The emitted target is runtime-optimized MIR, so it validates the composed optimization pipeline rather than one isolated pass.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- unchecked operations rely on optimizer assumptions without adding observable UB.
- uninhabited type handling can make blocks unreachable.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `skip-filecheck`, `compile-flags: -O -Zmir-opt-level=2 -Cdebuginfo=0`.
- 1 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
