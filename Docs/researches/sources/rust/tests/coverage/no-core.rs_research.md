# Research: sources/rust/tests/coverage/no-core.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Source has 12 lines and lives in `sources/rust/tests/coverage`.
- Detected 1 compiletest directive lines.
- Extracted 1 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `main`: function declared as `fn main()`.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `extern crate std`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.
- Cross-crate behavior is explicit through `extern crate`, usually paired with an auxiliary source in the provided list.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.

## Test/Build Signals
- Directives: //@ edition: 2021.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.
- The crate opts out of the normal standard library surface, making build assumptions narrower than ordinary Rust code.

## Local Notes
- Representative directives: //@ edition: 2021.
