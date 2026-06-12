# Research: sources/rust/tests/coverage/attr/off-on-sandwich.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Coverage attributes or flags are part of the contract and distinguish instrumented from excluded regions.
- Source has 53 lines and lives in `sources/rust/tests/coverage/attr`.
- Detected 2 compiletest directive lines.
- Extracted 10 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `do_stuff`: function declared as `fn do_stuff()`.
- `dense_a`: function declared as `fn dense_a()`.
- `dense_b`: function declared as `fn dense_b()`.
- `dense_c`: function declared as `fn dense_c()`.
- `sparse_a`: function declared as `fn sparse_a()`.
- `sparse_b`: function declared as `fn sparse_b()`.
- `sparse_c`: function declared as `fn sparse_c()`.
- `sparse_d`: function declared as `fn sparse_d()`.
- `sparse_e`: function declared as `fn sparse_e()`.
- `main`: function declared as `fn main()`.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.

## Dependencies
- No explicit imports, auxiliary crates, or compile flags were detected in this file.

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.

## Test/Build Signals
- Directives: //@ edition: 2021.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ edition: 2021; //@ reference: attributes.coverage.nesting.
