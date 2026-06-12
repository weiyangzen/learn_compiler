# Research: sources/rust/tests/mir-opt/simplify_locals_removes_unused_discriminant_reads.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around simplify locals removes unused discriminant reads for `simplify locals removes unused discriminant reads` and anchors expected MIR changes through 1 emitted MIR target(s).
The file has 15 source line(s), with about 9 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `map`, `main`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
The source creates match dispatch so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR simplify_locals_removes_unused_discriminant_reads.map.SimplifyLocals-before-const-prop.diff`.

## Dependencies
- depends only on the Rust standard/prelude surface plus the compiletest harness directives in the file.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: SimplifyLocals-before-const-prop`.

## Risks
- expected MIR output is tightly coupled to optimizer pass ordering and textual diff stability.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `skip-filecheck`, `test-mir-pass: SimplifyLocals-before-const-prop`.
- 1 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
