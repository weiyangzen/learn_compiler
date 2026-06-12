# Research: sources/rust/tests/incremental/macro_export.rs

## Purpose
FIXME(#62277): could be check-pass? This test case makes sure that we can compile with incremental compilation enabled when there are macros exported from this crate. (See #37756)

## Important APIs/Data Structures
- `macro_rules! some_macro`

## Control Flow
- Control flow is minimal; the fixture mainly depends on declarations, attributes, and revision-gated definitions.
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- crate macro export namespace
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: bpass1 bpass2 bpass3`; `ignore-backends: gcc`.

## Risks
- The fixture is compact, so simplifying names, cfgs, or type relationships can erase the original regression shape.

## Test/Build Signals
- directive `revisions: bpass1 bpass2 bpass3`
- directive `ignore-backends: gcc`

