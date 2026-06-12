# Research: sources/rust/tests/mir-opt/instsimplify/bool_compare.rs

## Purpose
This MIR test exercises MIR instruction simplification for `bool compare` and anchors expected MIR changes through 8 emitted MIR target(s).
The file has 68 source line(s), with about 34 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `eq_true`, `true_eq`, `ne_true`, `true_ne`, `eq_false`, `false_eq`, `ne_false`, `false_ne`, `main`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
The source creates conditional branch so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR bool_compare.eq_true.InstSimplify-after-simplifycfg.diff`; `EMIT_MIR bool_compare.true_eq.InstSimplify-after-simplifycfg.diff`; `EMIT_MIR bool_compare.ne_true.InstSimplify-after-simplifycfg.diff`; `EMIT_MIR bool_compare.true_ne.InstSimplify-after-simplifycfg.diff`; `EMIT_MIR bool_compare.eq_false.InstSimplify-after-simplifycfg.diff`; plus 3 more.
Representative assertions: `CHECK-LABEL: fn eq_true(`; `CHECK-NOT: Eq(`; `CHECK-LABEL: fn true_eq(`; `CHECK-NOT: Eq(`; `CHECK-LABEL: fn ne_true(`; plus 11 more.

## Dependencies
- depends only on the Rust standard/prelude surface plus the compiletest harness directives in the file.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: InstSimplify-after-simplifycfg`.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: InstSimplify-after-simplifycfg`.
- 8 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 16 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
