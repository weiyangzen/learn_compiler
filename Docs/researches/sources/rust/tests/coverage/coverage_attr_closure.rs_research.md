# Research: sources/rust/tests/coverage/coverage_attr_closure.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Coverage attributes or flags are part of the contract and distinguish instrumented from excluded regions.
- Source has 42 lines and lives in `sources/rust/tests/coverage`.
- Detected 1 compiletest directive lines.
- Extracted 5 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `contains_closures_on`: function declared as `fn contains_closures_on()`.
- `contains_closures_off`: function declared as `fn contains_closures_off()`.
- `main`: function declared as `fn main()`.
- `GLOBAL_CLOSURE_ON`: compile-time/global item declared as `static GLOBAL_CLOSURE_ON: fn(&str) = #[coverage(on)] |input: &str| { println!("{input}");`.
- `GLOBAL_CLOSURE_OFF`: compile-time/global item declared as `static GLOBAL_CLOSURE_OFF: fn(&str) = #[coverage(off)] |input: &str| { println!("{input}");`.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.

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
