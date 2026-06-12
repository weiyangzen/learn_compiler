# Research: sources/rust/tests/mir-opt/inline/recursion_limit_prevents_cycle_discovery.rs

## Purpose
This Rust compiler test exercises MIR inlining behavior and call-site rewriting for `recursion limit prevents cycle discovery` and records the source-level scenario that should continue to compile or optimize consistently.
The file has 54 source line(s), with about 40 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `eq`, `lots_of_calls`; impl blocks for `Compare for BundleInner `, `Compare for Resource `, `Compare for $n `; macros/calls of interest `units`.
- structs `BundleInner`; enums `Resource`.

## Control Flow
The source creates match dispatch, for loop so that MIR construction and later passes expose the targeted behavior.

## Dependencies
- import statements: `extern crate wrapper`, `use wrapper::{Compare, wrap}`.
- compile flags: `compile-flags: -Zmir-opt-level=2 -Zinline-mir`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- recursive/cyclic inlining must terminate and respect recursion limits.
- uninhabited type handling can make blocks unreachable.

## Test/Build Signals
- 3 compiletest directive(s), including `aux-build: wrapper.rs`, `compile-flags: -Zmir-opt-level=2 -Zinline-mir`, `skip-filecheck`.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
