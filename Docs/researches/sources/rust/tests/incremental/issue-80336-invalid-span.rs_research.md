# Research: sources/rust/tests/incremental/issue-80336-invalid-span.rs

## Purpose
Regression test for issue #80336 Test that we properly handle encoding, decoding, and hashing of spans with an invalid location and non-root `SyntaxContext`

## Important APIs/Data Structures
- `fn main`

## Control Flow
- `for` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions:rpass1 rpass2`; `only-x86_64`; `ignore-backends: gcc`.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- The fixture is compact, so simplifying names, cfgs, or type relationships can erase the original regression shape.

## Test/Build Signals
- directive `revisions:rpass1 rpass2`
- directive `only-x86_64`
- directive `ignore-backends: gcc`

