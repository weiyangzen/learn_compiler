# Research: sources/rust/tests/incremental/lto.rs

## Purpose
Incremental compiler regression fixture for `lto`.

## Important APIs/Data Structures
- `struct X`
- `fn make`
- `fn new`
- `fn sum`
- `fn assert_sum`
- `fn main`
- `mod x`
- `mod y`

## Control Flow
- `cfg` appears 2 times
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use x`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `no-prefer-dynamic`; `revisions:rpass1 rpass2`; `compile-flags: -C lto`; `ignore-backends: gcc`.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- The fixture is compact, so simplifying names, cfgs, or type relationships can erase the original regression shape.

## Test/Build Signals
- directive `no-prefer-dynamic`
- directive `revisions:rpass1 rpass2`
- directive `compile-flags: -C lto`
- directive `ignore-backends: gcc`

