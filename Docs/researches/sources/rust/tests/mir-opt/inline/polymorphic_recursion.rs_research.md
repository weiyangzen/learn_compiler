# Research: sources/rust/tests/mir-opt/inline/polymorphic_recursion.rs

## Purpose
This Rust compiler test exercises MIR inlining behavior and call-site rewriting for `polymorphic recursion` and records the source-level scenario that should continue to compile or optimize consistently.
The file has 26 source line(s), with about 17 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `hoge`, `inner`; macros/calls of interest `emit`.
- traits `Tr`; type aliases `lib`, `Next`.

## Control Flow
The source creates loop so that MIR construction and later passes expose the targeted behavior.

## Dependencies
- compile flags: `compile-flags: --crate-type lib`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- recursive/cyclic inlining must terminate and respect recursion limits.

## Test/Build Signals
- 2 compiletest directive(s), including `skip-filecheck`, `compile-flags: --crate-type lib`.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
