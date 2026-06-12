# Research: sources/rust/tests/coverage/long_and_wide.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Source has 150 lines and lives in `sources/rust/tests/coverage`.
- Detected 1 compiletest directive lines.
- Extracted 4 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `main`: function declared as `fn main()`.
- `wide_function`: function declared as `fn wide_function()`.
- `long_function`: function declared as `fn long_function()`.
- `far_function`: function declared as `fn far_function()`.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.

## Dependencies
- `// ignore-tidy-linelength`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.

## Test/Build Signals
- Directives: //@ edition: 2021.

## Local Notes
- Representative directives: //@ edition: 2021.
