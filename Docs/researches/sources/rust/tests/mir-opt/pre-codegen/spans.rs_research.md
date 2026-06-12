# Research: sources/rust/tests/mir-opt/pre-codegen/spans.rs

## Purpose
This MIR test exercises runtime-optimized MIR before code generation for `spans` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 16 source line(s), with about 7 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `outer`, `inner`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
Control flow is primarily straight-line calls among 2 functions, designed to make the optimizer transformation easy to isolate.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR spans.outer.runtime-optimized.after.mir`.

## Dependencies
- compile flags: `compile-flags: -Zmir-include-spans -C debuginfo=full`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- The emitted target is runtime-optimized MIR, so it validates the composed optimization pipeline rather than one isolated pass.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `skip-filecheck`, `compile-flags: -Zmir-include-spans -C debuginfo=full`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
