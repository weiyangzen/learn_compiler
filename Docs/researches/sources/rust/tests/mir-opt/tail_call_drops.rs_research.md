# Research: sources/rust/tests/mir-opt/tail_call_drops.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around tail call drops for `tail call drops` and anchors expected MIR changes through 5 emitted MIR target(s).
The file has 41 source line(s), with about 21 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `f`, `g`, `f_with_arg`, `g_with_arg`, `main`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `explicit_tail_calls`.

## Control Flow
Control flow is primarily straight-line calls among 5 functions, designed to make the optimizer transformation easy to isolate.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR tail_call_drops.f.built.after.mir`; `EMIT_MIR tail_call_drops.f.ElaborateDrops.diff`; `EMIT_MIR tail_call_drops.f_with_arg.built.after.mir`; `EMIT_MIR tail_call_drops.f_with_arg.ElaborateDrops.diff`.

## Dependencies
- feature gates: `explicit_tail_calls`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- drop elaboration and unwind paths can change block structure.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `skip-filecheck`.
- 5 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
