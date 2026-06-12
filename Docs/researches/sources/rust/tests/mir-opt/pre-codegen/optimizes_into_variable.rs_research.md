# Research: sources/rust/tests/mir-opt/pre-codegen/optimizes_into_variable.rs

## Purpose
This MIR test exercises runtime-optimized MIR before code generation for `optimizes into variable` and anchors expected MIR changes through 6 emitted MIR target(s).
The file has 19 source line(s), with about 9 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `main`.
- structs `Point`.

## Control Flow
Control flow is intentionally small and mostly straight-line, making the expected MIR or pretty output attributable to the focused construct.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR_FOR_EACH_BIT_WIDTH`; `EMIT_MIR optimizes_into_variable.main.ScalarReplacementOfAggregates.diff`; `EMIT_MIR optimizes_into_variable.main.GVN.diff`; `EMIT_MIR optimizes_into_variable.main.SimplifyLocals-final.after.mir`; plus 1 more.

## Dependencies
- compile flags: `compile-flags: -C overflow-checks=on -Zdump-mir-exclude-alloc-bytes`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- The emitted target is runtime-optimized MIR, so it validates the composed optimization pipeline rather than one isolated pass.

## Risks
- expected MIR output is tightly coupled to optimizer pass ordering and textual diff stability.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `skip-filecheck`, `compile-flags: -C overflow-checks=on -Zdump-mir-exclude-alloc-bytes`.
- 6 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
