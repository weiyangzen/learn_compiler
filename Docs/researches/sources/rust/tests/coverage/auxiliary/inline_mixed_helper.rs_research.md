# Research: sources/rust/tests/coverage/auxiliary/inline_mixed_helper.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Source has 13 lines and lives in `sources/rust/tests/coverage/auxiliary`.
- Detected 2 compiletest directive lines.
- Extracted 3 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `inline_me`: public function declared as `pub fn inline_me()`.
- `no_inlining_please`: public function declared as `pub fn no_inlining_please()`.
- `generic`: public function declared as `pub fn generic<T>()`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.

## Dependencies
- `//@ compile-flags: -Cinstrument-coverage=on`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.

## Test/Build Signals
- Directives: //@ edition: 2021; //@ compile-flags: -Cinstrument-coverage=on.

## Local Notes
- Representative directives: //@ edition: 2021; //@ compile-flags: -Cinstrument-coverage=on.
