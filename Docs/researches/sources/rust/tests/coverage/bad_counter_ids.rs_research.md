# Research: sources/rust/tests/coverage/bad_counter_ids.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Coverage attributes or flags are part of the contract and distinguish instrumented from excluded regions.
- Source has 67 lines and lives in `sources/rust/tests/coverage`.
- Detected 2 compiletest directive lines.
- Extracted 10 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `eq_good`: function declared as `fn eq_good()`.
- `eq_good_message`: function declared as `fn eq_good_message()`.
- `ne_good`: function declared as `fn ne_good()`.
- `ne_good_message`: function declared as `fn ne_good_message()`.
- `eq_bad`: function declared as `fn eq_bad()`.
- `eq_bad_message`: function declared as `fn eq_bad_message()`.
- `ne_bad`: function declared as `fn ne_bad()`.
- `ne_bad_message`: function declared as `fn ne_bad_message()`.
- `main`: function declared as `fn main()`.
- `Foo`: data type declared as `struct Foo(u32)`.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.
- Panic-capable calls are part of the observable control flow or codegen item set.

## Dependencies
- `//@ compile-flags: -Copt-level=0 -Zmir-opt-level=3`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ edition: 2021; //@ compile-flags: -Copt-level=0 -Zmir-opt-level=3.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ edition: 2021; //@ compile-flags: -Copt-level=0 -Zmir-opt-level=3.
