# Research: sources/rust/tests/incremental/no_mangle.rs

## Purpose
Incremental compiler regression fixture for `no_mangle`.

## Important APIs/Data Structures
- No substantial public API is exported; the file is mainly a compiletest fixture with attributes and revision gates.

## Control Flow
- Control flow is minimal; the fixture mainly depends on declarations, attributes, and revision-gated definitions.
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: cpass1 cpass2`; `compile-flags: --crate-type cdylib`; `needs-crate-type: cdylib`.

## Risks
- Strict lint levels intentionally convert unused attributes or features into failures.

## Test/Build Signals
- directive `revisions: cpass1 cpass2`
- directive `compile-flags: --crate-type cdylib`
- directive `needs-crate-type: cdylib`

