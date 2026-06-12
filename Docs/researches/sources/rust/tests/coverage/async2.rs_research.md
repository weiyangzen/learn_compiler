# Research: sources/rust/tests/coverage/async2.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Coverage attributes or flags are part of the contract and distinguish instrumented from excluded regions.
- Source has 34 lines and lives in `sources/rust/tests/coverage`.
- Detected 2 compiletest directive lines.
- Extracted 4 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `non_async_func`: async function declared as `fn non_async_func()`.
- `async_func`: async function declared as `async fn async_func()`.
- `async_func_just_println`: async function declared as `async fn async_func_just_println()`.
- `main`: function declared as `fn main()`.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Conditional paths are present and are important for coverage, diagnostics, or codegen shape.
- Async lowering is part of the path, so futures, poll boundaries, or generated state machines affect the result.

## Dependencies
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
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ edition: 2018; //@ aux-build: executor.rs.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ edition: 2018; //@ aux-build: executor.rs.
