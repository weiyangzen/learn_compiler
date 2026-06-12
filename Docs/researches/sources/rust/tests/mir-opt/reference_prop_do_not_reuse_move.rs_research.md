# Research: sources/rust/tests/mir-opt/reference_prop_do_not_reuse_move.rs

## Purpose
This Rust compiler test exercises MIR optimization regression behavior around reference prop do not reuse move for `reference prop do not reuse move` and records the source-level scenario that should continue to compile or optimize consistently.
The file has 44 source line(s), with about 37 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `opaque`, `fn0`; impl blocks for `Sized, _: impl Sized) `; macros/calls of interest `mir`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `custom_mir`, `core_intrinsics`.

## Control Flow
Control flow is primarily straight-line calls among 2 functions, designed to make the optimizer transformation easy to isolate.
Representative assertions: `CHECK-LABEL: fn0`; `CHECK: _9 = opaque::<&u8, &u64>(copy (_2.1: &u8), copy _6) -> [return: bb1, unwind unreachable];`.

## Dependencies
- import statements: `use std::intrinsics::mir::*`.
- feature gates: `custom_mir`, `core_intrinsics`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: ReferencePropagation`.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: ReferencePropagation`.
- 2 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
