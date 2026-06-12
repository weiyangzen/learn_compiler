# Research: sources/rust/tests/coverage/no_spans.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Coverage attributes or flags are part of the contract and distinguish instrumented from excluded regions.
- Source has 24 lines and lives in `sources/rust/tests/coverage`.
- Detected 1 compiletest directive lines.
- Extracted 4 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `main`: function declared as `fn main()`.
- `fn $name () -> impl Fn() $body } } macro_that_defines_a_function!`: function declared as `fn $name () -> impl Fn() $body } } macro_that_defines_a_function!`.
- `affected_function`: function declared as `fn affected_function()`.
- `macro_that_defines_a_function`: local macro used to shape repeated test code or spans.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- No explicit imports, auxiliary crates, or compile flags were detected in this file.

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ edition: 2021.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ edition: 2021.
