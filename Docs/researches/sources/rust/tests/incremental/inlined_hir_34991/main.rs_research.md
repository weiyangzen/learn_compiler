# Research: sources/rust/tests/incremental/inlined_hir_34991/main.rs

## Purpose
Regression test for #34991: an ICE occurred here because we inline some of the vector routines and give them a local def-id `X`. This got hashed after codegen (`hir_owner(X)`). When we load back up, we get an error because the `X` is remapped to the original def-id (in libstd), and we can't hash a HIR node from std.

## Important APIs/Data Structures
- `fn foo`
- `fn bar`
- `fn main`

## Control Flow
- `for` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use std::vec::Vec`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions:rpass1 rpass2`; `ignore-backends: gcc`.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- The fixture is compact, so simplifying names, cfgs, or type relationships can erase the original regression shape.

## Test/Build Signals
- directive `revisions:rpass1 rpass2`
- directive `ignore-backends: gcc`
- feature gates: `rustc_attrs`

