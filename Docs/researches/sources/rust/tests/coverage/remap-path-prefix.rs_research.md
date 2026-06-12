# Research: sources/rust/tests/coverage/remap-path-prefix.rs

## Purpose
- Coverage instrumentation test that exercises source mapping, counters, regions, or reporting behavior.
- Source has 17 lines and lives in `sources/rust/tests/coverage`.
- Detected 5 compiletest directive lines.
- Extracted 1 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `main`: function declared as `fn main()`.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.

## Dependencies
- `//@ compile-flags: --remap-path-prefix={{src-base}}=remapped`
- `//@[with_coverage_scope] compile-flags: --remap-path-scope=coverage`
- `//@[with_object_scope] compile-flags: --remap-path-scope=object`
- `//@[with_macro_scope] compile-flags: --remap-path-scope=macro`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Coverage tests integrate with rustc coverage instrumentation and llvm-cov report generation.

## Risks
- Coverage output is sensitive to span preservation, macro expansion, optimization level, and llvm-cov formatting.

## Test/Build Signals
- Directives: //@ revisions: with_remap with_coverage_scope with_object_scope with_macro_scope; //@ compile-flags: --remap-path-prefix={{src-base}}=remapped; //@[with_coverage_scope] compile-flags: --remap-path-scope=coverage; //@[with_object_scope] compile-flags: --remap-path-scope=object; //@[with_macro_scope] compile-flags: --remap-path-scope=macro.

## Local Notes
- Representative directives: //@ revisions: with_remap with_coverage_scope with_object_scope with_macro_scope; //@ compile-flags: --remap-path-prefix={{src-base}}=remapped; //@[with_coverage_scope] compile-flags: --remap-path-scope=coverage; //@[with_object_scope] compile-flags: --remap-path-scope=object; //@[with_macro_scope] compile-flags: --remap-path-scope=macro.
