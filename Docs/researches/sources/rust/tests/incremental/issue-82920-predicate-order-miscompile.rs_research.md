# Research: sources/rust/tests/incremental/issue-82920-predicate-order-miscompile.rs

## Purpose
Re-order traits 'One' and 'Two' between compilation sessions

## Important APIs/Data Structures
- `trait MyTrait`
- `fn method_one`
- `fn method_two`
- `fn main`
- `trait One`
- `trait Two`
- `impl One for T`
- `impl Two for T`
- `impl MyTrait for T`

## Control Flow
- `cfg` appears 2 times
- `for` appears 3 times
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

