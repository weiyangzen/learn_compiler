# Research: sources/rust/tests/mir-opt/strip_debuginfo.rs

## Purpose
This Rust compiler test exercises MIR optimization regression behavior around strip debuginfo for `strip debuginfo` and records the source-level scenario that should continue to compile or optimize consistently.
The file has 39 source line(s), with about 15 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `tiny_function`, `opaque`, `looping_function`, `main`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
The source creates while loop so that MIR construction and later passes expose the targeted behavior.
Representative assertions: `CHECK: fn tiny_function`; `CHECK: debug end => _1;`; `CHECK: fn looping_function`; `CHECK: debug end => _1;`.

## Dependencies
- depends only on the Rust standard/prelude surface plus the compiletest harness directives in the file.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 4 compiletest directive(s), including `revisions: NONE TINY ALL`, `[NONE] compile-flags: -Zmir_strip_debuginfo=none`, `[TINY] compile-flags: -Zmir_strip_debuginfo=locals-in-tiny-functions`, `[ALL] compile-flags: -Zmir_strip_debuginfo=all-locals`.
- 4 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
