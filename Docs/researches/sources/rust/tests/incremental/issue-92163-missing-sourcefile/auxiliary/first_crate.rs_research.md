# Research: sources/rust/tests/incremental/issue-92163-missing-sourcefile/auxiliary/first_crate.rs

## Purpose
Auxiliary crate or module used by a paired incremental regression test for `issue-92163-missing-sourcefile`.

## Important APIs/Data Structures
- `enum Foo`

## Control Flow
- Control flow is minimal; the fixture mainly depends on declarations, attributes, and revision-gated definitions.
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- The file integrates through compiletest incremental revision handling.

## Risks
- The fixture is compact, so simplifying names, cfgs, or type relationships can erase the original regression shape.

## Test/Build Signals
- The source has no explicit compiletest directives beyond default build behavior.

