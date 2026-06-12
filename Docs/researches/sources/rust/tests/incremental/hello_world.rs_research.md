# Research: sources/rust/tests/incremental/hello_world.rs

## Purpose
Incremental compiler regression fixture for `hello_world`.

## Important APIs/Data Structures
- `fn main`
- `fn xxxx`
- `fn yyyy`
- `fn z`
- `mod x`
- `mod y`
- `mod z`

## Control Flow
- `cfg` appears 4 times
- `rustc_clean` appears 2 times
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use x`
- `use y`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: rpass1 rpass2`; `compile-flags: -Z query-dep-graph`; `ignore-backends: gcc`.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- Reuse assertions are coupled to rustc query or codegen partition names.

## Test/Build Signals
- directive `revisions: rpass1 rpass2`
- directive `compile-flags: -Z query-dep-graph`
- directive `ignore-backends: gcc`
- feature gates: `rustc_attrs`
- contains 2 `#[rustc_clean]` assertions

