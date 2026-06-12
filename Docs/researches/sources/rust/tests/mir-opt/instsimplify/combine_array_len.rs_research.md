# Research: sources/rust/tests/mir-opt/instsimplify/combine_array_len.rs

## Purpose
This MIR test exercises MIR instruction simplification for `combine array len` and anchors expected MIR changes through 3 emitted MIR target(s).
The file has 25 source line(s), with about 14 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `norm2`, `normN`, `main`; macros/calls of interest `assert_eq`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
Control flow is primarily straight-line calls among 3 functions, designed to make the optimizer transformation easy to isolate.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR combine_array_len.norm2.InstSimplify-after-simplifycfg.diff`; `EMIT_MIR combine_array_len.normN.InstSimplify-after-simplifycfg.diff`.
Representative assertions: `CHECK-LABEL: fn norm2(`; `CHECK-NOT: PtrMetadata(`; `CHECK-LABEL: fn normN(`; `CHECK-NOT: PtrMetadata(`.

## Dependencies
- depends only on the Rust standard/prelude surface plus the compiletest harness directives in the file.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: InstSimplify-after-simplifycfg`.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: InstSimplify-after-simplifycfg`.
- 3 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 4 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
