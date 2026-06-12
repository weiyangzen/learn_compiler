# Research: sources/rust/tests/mir-opt/optimize_none.rs

## Purpose
This Rust compiler test exercises MIR optimization regression behavior around optimize none for `optimize none` and records the source-level scenario that should continue to compile or optimize consistently.
The file has 33 source line(s), with about 10 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `add_noopt`, `const_branch`, `main`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `optimize_attribute`.

## Control Flow
The source creates conditional branch so that MIR construction and later passes expose the targeted behavior.
Representative assertions: `CHECK-LABEL: fn add_noopt(`; `CHECK: AddWithOverflow(const 1_i32, const 2_i32);`; `CHECK-NEXT: assert`; `CHECK-LABEL: fn const_branch(`; `CHECK: [[BOOL:_[0-9]+]] = const true;`; plus 10 more.

## Dependencies
- feature gates: `optimize_attribute`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 3 compiletest directive(s), including `revisions: NO-OPT SPEED-OPT`, `[NO-OPT] compile-flags: -Copt-level=0`, `[SPEED-OPT] compile-flags: -Copt-level=3 -Coverflow-checks=y`.
- 15 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
