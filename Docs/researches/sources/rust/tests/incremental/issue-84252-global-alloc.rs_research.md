# Research: sources/rust/tests/incremental/issue-84252-global-alloc.rs

## Purpose
Incremental compiler regression fixture for `issue-84252-global-alloc`.

## Important APIs/Data Structures
- `static ALLOC`

## Control Flow
- `cfg` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use std::alloc::System`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: bpass1 bpass2`; `needs-crate-type: cdylib`.

## Risks
- The fixture is compact, so simplifying names, cfgs, or type relationships can erase the original regression shape.

## Test/Build Signals
- directive `revisions: bpass1 bpass2`
- directive `needs-crate-type: cdylib`

