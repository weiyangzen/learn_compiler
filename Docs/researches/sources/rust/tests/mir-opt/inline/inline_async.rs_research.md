# Research: sources/rust/tests/mir-opt/inline/inline_async.rs

## Purpose
This Rust compiler test exercises MIR inlining behavior and call-site rewriting for `inline async` and records the source-level scenario that should continue to compile or optimize consistently.
The file has 19 source line(s), with about 10 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `g`, `h`; impl blocks for `S `.
- structs `S`.

## Control Flow
The source creates for loop, async state machine so that MIR construction and later passes expose the targeted behavior.

## Dependencies
- depends only on the Rust standard/prelude surface plus the compiletest harness directives in the file.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks

## Test/Build Signals
- 2 compiletest directive(s), including `skip-filecheck`, `edition:2018`.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
