# Research: sources/rust/tests/codegen-units/partitioning/auxiliary/cgu_explicit_inlining.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- Source has 10 lines and lives in `sources/rust/tests/codegen-units/partitioning/auxiliary`.
- Extracted 3 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `inlined`: public function declared as `pub fn inlined()`.
- `always_inlined`: public function declared as `pub fn always_inlined()`.
- `never_inlined`: public function declared as `pub fn never_inlined()`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.

## Dependencies
- No explicit imports, auxiliary crates, or compile flags were detected in this file.

## Integration Points
- Integration is limited to rustc compiling this isolated fixture under the listed compiletest directives.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- The main signal is successful compilation/type checking of the isolated fixture under the Rust test harness.
