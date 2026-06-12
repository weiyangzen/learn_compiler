# Research: sources/rust/tests/coverage/inline-dead.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Source has 25 lines and lives in `sources/rust/tests/coverage`.
- Detected 1 compiletest directive lines.
- Extracted 3 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `main`: function declared as `fn main()`.
- `live`: function declared as `fn live<const B: bool>() -> u32`.
- `dead`: function declared as `fn dead() -> u32`.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Conditional paths are present and are important for coverage, diagnostics, or codegen shape.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.
- Panic-capable calls are part of the observable control flow or codegen item set.

## Dependencies
- `//@ compile-flags: -Zinline-mir -Cdebug-assertions=off`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ compile-flags: -Zinline-mir -Cdebug-assertions=off.

## Local Notes
- Representative directives: //@ compile-flags: -Zinline-mir -Cdebug-assertions=off.
