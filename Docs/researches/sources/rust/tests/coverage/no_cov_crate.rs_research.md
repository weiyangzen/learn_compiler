# Research: sources/rust/tests/coverage/no_cov_crate.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Coverage attributes or flags are part of the contract and distinguish instrumented from excluded regions.
- Source has 90 lines and lives in `sources/rust/tests/coverage`.
- Detected 2 compiletest directive lines.
- Extracted 12 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `do_not_add_coverage_1`: function declared as `fn do_not_add_coverage_1()`.
- `do_not_add_coverage_2`: function declared as `fn do_not_add_coverage_2()`.
- `do_not_add_coverage_not_called`: function declared as `fn do_not_add_coverage_not_called()`.
- `add_coverage_1`: function declared as `fn add_coverage_1()`.
- `add_coverage_2`: function declared as `fn add_coverage_2()`.
- `add_coverage_not_called`: function declared as `fn add_coverage_not_called()`.
- `outer_not_covered`: public function declared as `pub fn outer_not_covered(is_true: bool)`.
- `inner`: function declared as `fn inner(is_true: bool)`.
- `outer`: public function declared as `pub fn outer(is_true: bool)`.
- `inner_not_covered`: function declared as `fn inner_not_covered(is_true: bool)`.
- `outer_both_covered`: public function declared as `pub fn outer_both_covered(is_true: bool)`.
- `main`: function declared as `fn main()`.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Conditional paths are present and are important for coverage, diagnostics, or codegen shape.

## Dependencies
- `mod nested_fns {`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ reference: attributes.coverage.intro; //@ reference: attributes.coverage.nesting.
