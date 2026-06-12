# Research: sources/rust/tests/mir-opt/inline/forced_dead_code.rs

## Purpose
This MIR test exercises MIR inlining behavior and call-site rewriting for `forced dead code` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 17 source line(s), with about 9 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `callee_forced`, `caller`, `main`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `rustc_attrs`.

## Control Flow
The source creates forced inline attribute so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR forced_dead_code.caller.ForceInline.diff`.
Representative assertions: `CHECK-LABEL: fn caller(`; `CHECK: (inlined callee_forced)`.

## Dependencies
- feature gates: `rustc_attrs`.
- compile flags: `compile-flags: -Copt-level=0 -Clink-dead-code`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `compile-flags: -Copt-level=0 -Clink-dead-code`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 2 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
