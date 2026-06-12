# Research: sources/rust/tests/coverage/async.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Coverage attributes or flags are part of the contract and distinguish instrumented from excluded regions.
- Source has 99 lines and lives in `sources/rust/tests/coverage`.
- Detected 3 compiletest directive lines.
- Extracted 16 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `c`: async function declared as `async fn c(x: u8) -> u8`.
- `d`: async function declared as `async fn d() -> u8`.
- `e`: async function declared as `async fn e() -> u8`.
- `f`: async function declared as `async fn f() -> u8`.
- `foo`: async function declared as `async fn foo() -> [bool`.
- `g`: async function declared as `async fn g(x: u8)`.
- `h`: async function declared as `async fn h(x: usize)`.
- `i`: async function declared as `async fn i(x: u8)`.
- `j`: function declared as `fn j(x: u8)`.
- `c`: function declared as `fn c(x: u8) -> u8`.
- `d`: function declared as `fn d() -> u8`.
- `f`: function declared as `fn f() -> u8`.
- Additional declarations are present; the report samples the first 12 of 16 extracted declarations.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Conditional paths are present and are important for coverage, diagnostics, or codegen shape.
- Match expressions introduce multiple arms that the test expects the compiler to handle distinctly.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.
- Async lowering is part of the path, so futures, poll boundaries, or generated state machines affect the result.

## Dependencies
- `//@ compile-flags: -Copt-level=1`
- `//@ aux-build: executor.rs`
- `extern crate executor`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.
- Cross-crate behavior is explicit through `extern crate`, usually paired with an auxiliary source in the provided list.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.
- Async lowering introduces generated types and state machines that can shift spans, symbols, and coverage regions.

## Test/Build Signals
- Directives: //@ edition: 2018; //@ compile-flags: -Copt-level=1; //@ aux-build: executor.rs.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ edition: 2018; //@ compile-flags: -Copt-level=1; //@ aux-build: executor.rs.
