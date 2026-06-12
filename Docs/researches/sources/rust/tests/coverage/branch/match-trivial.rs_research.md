# Research: sources/rust/tests/coverage/branch/match-trivial.rs

## Purpose
- Coverage test for branch instrumentation and llvm-cov branch counters.
- Coverage attributes or flags are part of the contract and distinguish instrumented from excluded regions.
- Source has 48 lines and lives in `sources/rust/tests/coverage/branch`.
- Detected 3 compiletest directive lines.
- Extracted 7 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `_uninhabited`: function declared as `fn _uninhabited(x: Uninhabited)`.
- `trivial`: function declared as `fn trivial(x: Trivial)`.
- `consume`: function declared as `fn consume<T>(x: T)`.
- `main`: function declared as `fn main()`.
- `Uninhabited`: data type declared as `enum Uninhabited`.
- `Trivial`: data type declared as `enum Trivial`.
- `no_merge`: local macro used to shape repeated test code or spans.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Match expressions introduce multiple arms that the test expects the compiler to handle distinctly.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags: -Zcoverage-options=branch`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ edition: 2021; //@ compile-flags: -Zcoverage-options=branch; //@ llvm-cov-flags: --show-branches=count.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ edition: 2021; //@ compile-flags: -Zcoverage-options=branch; //@ llvm-cov-flags: --show-branches=count.
