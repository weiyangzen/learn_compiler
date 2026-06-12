# Research: sources/rust/tests/mir-opt/inline/auxiliary/wrapper.rs

## Purpose
This Rust compiler test exercises MIR inlining behavior and call-site rewriting for `wrapper` and records the source-level scenario that should continue to compile or optimize consistently.
The file has 10 source line(s), with about 6 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `eq`, `wrap`.
- traits `Compare`.

## Control Flow
Control flow is primarily straight-line calls among 2 functions, designed to make the optimizer transformation easy to isolate.

## Dependencies
- compile flags: `compile-flags: -O`.
- auxiliary crate file consumed by nearby inline tests rather than a standalone MIR diff test.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- expected MIR output is tightly coupled to optimizer pass ordering and textual diff stability.

## Test/Build Signals
- 2 compiletest directive(s), including `no-prefer-dynamic`, `compile-flags: -O`.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
