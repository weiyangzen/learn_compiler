# Research: sources/rust/tests/incremental/mir-opt.rs

## Purpose
MIR optimizations can create expansions after the TyCtxt has been created. This test verifies that those expansions can be decoded correctly.

## Important APIs/Data Structures
- `fn main`

## Control Flow
- `if` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions:rpass1 rpass2`; `compile-flags: -Z query-dep-graph -Z mir-opt-level=3`; `ignore-backends: gcc`.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- The fixture is compact, so simplifying names, cfgs, or type relationships can erase the original regression shape.

## Test/Build Signals
- directive `revisions:rpass1 rpass2`
- directive `compile-flags: -Z query-dep-graph -Z mir-opt-level=3`
- directive `ignore-backends: gcc`

