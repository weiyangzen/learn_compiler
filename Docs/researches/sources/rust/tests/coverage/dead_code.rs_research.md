# Research: sources/rust/tests/coverage/dead_code.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Source has 37 lines and lives in `sources/rust/tests/coverage`.
- Extracted 3 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `unused_pub_fn_not_in_library`: public function declared as `pub fn unused_pub_fn_not_in_library()`.
- `unused_fn`: function declared as `fn unused_fn()`.
- `main`: function declared as `fn main()`.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Conditional paths are present and are important for coverage, diagnostics, or codegen shape.

## Dependencies
- No explicit imports, auxiliary crates, or compile flags were detected in this file.

## Integration Points
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.

## Test/Build Signals
- The main signal is successful compilation/type checking of the isolated fixture under the Rust test harness.
