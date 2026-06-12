# Research: sources/rust/tests/incremental/krate_reassign_34991/main.rs

## Purpose
Incremental compiler regression fixture for `main`.

## Important APIs/Data Structures
- `fn use_x`
- `fn main`

## Control Flow
- `cfg` appears 3 times
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- external crate `a`
- test directive `aux-build:a.rs`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `aux-build:a.rs`; `revisions:rpass1 rpass2`; `ignore-backends: gcc`.
- It participates in a multi-crate test through extern crate loading or `aux-build` metadata.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- Auxiliary crate metadata loading is behavior under test, not incidental scaffolding.

## Test/Build Signals
- directive `aux-build:a.rs`
- directive `revisions:rpass1 rpass2`
- directive `ignore-backends: gcc`
- feature gates: `rustc_attrs`

