# Research: sources/rust/tests/mir-opt/simplify_locals_removes_unused_consts.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around simplify locals removes unused consts for `simplify locals removes unused consts` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 20 source line(s), with about 10 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `use_zst`, `use_u8`, `main`.
- structs `Temp`.

## Control Flow
Control flow is primarily straight-line calls among 3 functions, designed to make the optimizer transformation easy to isolate.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR simplify_locals_removes_unused_consts.main.SimplifyLocals-before-const-prop.diff`.

## Dependencies
- compile flags: `compile-flags: -C overflow-checks=no`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: SimplifyLocals-before-const-prop`.

## Risks
- expected MIR output is tightly coupled to optimizer pass ordering and textual diff stability.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 3 compiletest directive(s), including `skip-filecheck`, `test-mir-pass: SimplifyLocals-before-const-prop`, `compile-flags: -C overflow-checks=no`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
