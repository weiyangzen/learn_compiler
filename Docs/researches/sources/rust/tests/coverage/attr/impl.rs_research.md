# Research: sources/rust/tests/coverage/attr/impl.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Coverage attributes or flags are part of the contract and distinguish instrumented from excluded regions.
- Source has 42 lines and lives in `sources/rust/tests/coverage/attr`.
- Detected 2 compiletest directive lines.
- Extracted 12 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `off_inherit`: function declared as `fn off_inherit()`.
- `off_on`: function declared as `fn off_on()`.
- `off_off`: function declared as `fn off_off()`.
- `on_inherit`: function declared as `fn on_inherit()`.
- `on_on`: function declared as `fn on_on()`.
- `on_off`: function declared as `fn on_off()`.
- `method`: function declared as `fn method()`.
- `main`: function declared as `fn main()`.
- `MyStruct`: data type declared as `struct MyStruct`.
- `MyTrait`: trait/API contract declared as `trait MyTrait`.
- Implementation block `impl MyStruct` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl MyTrait for MyStruct` supplies methods, trait behavior, or monomorphization roots.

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
