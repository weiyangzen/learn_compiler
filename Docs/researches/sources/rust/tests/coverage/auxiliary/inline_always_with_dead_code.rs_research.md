# Research: sources/rust/tests/coverage/auxiliary/inline_always_with_dead_code.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Source has 22 lines and lives in `sources/rust/tests/coverage/auxiliary`.
- Detected 1 compiletest directive lines.
- Extracted 3 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `called`: public function declared as `pub fn called()`.
- `uncalled`: function declared as `fn uncalled()`.
- `call_me`: public function declared as `pub fn call_me()`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.

## Dependencies
- `//@ compile-flags: -Cinstrument-coverage -Ccodegen-units=4 -Copt-level=0`
- `mod foo {`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.

## Test/Build Signals
- Directives: //@ compile-flags: -Cinstrument-coverage -Ccodegen-units=4 -Copt-level=0.

## Local Notes
- Representative directives: //@ compile-flags: -Cinstrument-coverage -Ccodegen-units=4 -Copt-level=0.
