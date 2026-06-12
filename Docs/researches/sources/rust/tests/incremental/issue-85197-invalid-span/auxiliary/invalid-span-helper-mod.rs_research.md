# Research: sources/rust/tests/incremental/issue-85197-invalid-span/auxiliary/invalid-span-helper-mod.rs

## Purpose
Use `:tt` instead of `:ident` so that we don't get a `None`-delimited group

## Important APIs/Data Structures
- `fn foo`
- `macro_rules! helper`

## Control Flow
- Control flow is minimal; the fixture mainly depends on declarations, attributes, and revision-gated definitions.
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- crate macro export namespace
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- The file integrates through compiletest incremental revision handling.

## Risks
- The fixture is compact, so simplifying names, cfgs, or type relationships can erase the original regression shape.

## Test/Build Signals
- The source has no explicit compiletest directives beyond default build behavior.

