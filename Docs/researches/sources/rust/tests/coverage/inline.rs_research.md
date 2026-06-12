# Research: sources/rust/tests/coverage/inline.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Source has 51 lines and lives in `sources/rust/tests/coverage`.
- Detected 1 compiletest directive lines.
- Extracted 7 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `main`: function declared as `fn main()`.
- `permutations`: function declared as `fn permutations<T: Copy + Display>(xs: &[T])`.
- `permutate`: function declared as `fn permutate<T: Copy + Display>(xs: &mut [T], k: usize)`.
- `length`: function declared as `fn length<T>(xs: &[T]) -> usize`.
- `swap`: function declared as `fn swap<T: Copy>(xs: &mut [T], i: usize, j: usize)`.
- `display`: function declared as `fn display<T: Display>(xs: &[T])`.
- `error`: function declared as `fn error()`.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Conditional paths are present and are important for coverage, diagnostics, or codegen shape.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.
- Panic-capable calls are part of the observable control flow or codegen item set.

## Dependencies
- `//@ compile-flags: -Zinline-mir`
- `use std::fmt::Display`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ compile-flags: -Zinline-mir.

## Local Notes
- Representative directives: //@ compile-flags: -Zinline-mir.
