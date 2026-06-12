# Research: sources/rust/tests/mir-opt/inline_var_debug_info_kept.rs

## Purpose
This Rust compiler test exercises MIR inlining behavior and call-site rewriting for `inline var debug info kept` and records the source-level scenario that should continue to compile or optimize consistently.
The file has 50 source line(s), with about 17 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `inline_fn1`, `inline_fn2`, `test`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
Control flow is primarily straight-line calls among 3 functions, designed to make the optimizer transformation easy to isolate.
Representative assertions: `CHECK-LABEL: fn test`; `CHECK-LABEL: (inlined inline_fn2)`; `CHECK-LABEL: (inlined inline_fn1)`.

## Dependencies
- depends only on the Rust standard/prelude surface plus the compiletest harness directives in the file.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: Inline`.

## Risks
- expected MIR output is tightly coupled to optimizer pass ordering and textual diff stability.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 6 compiletest directive(s), including `test-mir-pass: Inline`, `revisions: PRESERVE FULL NONE LIMITED`, `[PRESERVE]compile-flags: -O -C debuginfo=0 -Zinline-mir-preserve-debug`, `[FULL]compile-flags: -O -C debuginfo=2`, `[NONE]compile-flags: -O -C debuginfo=0`, `[LIMITED]compile-flags: -O -C debuginfo=1`.
- 3 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
