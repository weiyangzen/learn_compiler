# Research: sources/rust/tests/coverage/attr/nested.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Coverage attributes or flags are part of the contract and distinguish instrumented from excluded regions.
- Source has 106 lines and lives in `sources/rust/tests/coverage/attr`.
- Detected 2 compiletest directive lines.
- Extracted 21 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `do_stuff`: function declared as `fn do_stuff()`.
- `outer_fn`: function declared as `fn outer_fn()`.
- `middle_fn`: function declared as `fn middle_fn()`.
- `inner_fn`: function declared as `fn inner_fn()`.
- `outer_method`: function declared as `fn outer_method(&self)`.
- `middle_method`: function declared as `fn middle_method(&self)`.
- `inner_method`: function declared as `fn inner_method(&self)`.
- `trait_method`: function declared as `fn trait_method(&self)`.
- `closure_expr`: function declared as `fn closure_expr()`.
- `closure_tail`: function declared as `fn closure_tail()`.
- `main`: function declared as `fn main()`.
- `MyOuter`: data type declared as `struct MyOuter`.
- Additional declarations are present; the report samples the first 12 of 21 extracted declarations.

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

## Test/Build Signals
- Directives: //@ edition: 2021.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ edition: 2021; //@ reference: attributes.coverage.nesting.
