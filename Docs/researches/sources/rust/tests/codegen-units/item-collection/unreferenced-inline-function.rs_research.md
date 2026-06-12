# Research: sources/rust/tests/codegen-units/item-collection/unreferenced-inline-function.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- Source has 9 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Extracted 1 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo`: public function declared as `pub fn foo() -> bool`.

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
