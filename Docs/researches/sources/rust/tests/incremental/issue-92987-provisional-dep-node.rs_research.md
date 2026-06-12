# Research: sources/rust/tests/incremental/issue-92987-provisional-dep-node.rs

## Purpose
Regression test for issue #92987 Tests that we properly manage `DepNode`s during trait evaluation involing an auto-trait cycle.

## Important APIs/Data Structures
- `struct CycleOne`
- `enum CycleOne`
- `struct CycleTwo`
- `fn assert_send`
- `fn bar`
- `fn main`

## Control Flow
- `cfg` appears 2 times
- `for` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: rpass1 rpass2`; `ignore-backends: gcc`.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- The fixture is compact, so simplifying names, cfgs, or type relationships can erase the original regression shape.

## Test/Build Signals
- directive `revisions: rpass1 rpass2`
- directive `ignore-backends: gcc`

