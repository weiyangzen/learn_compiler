# Research: sources/rust/tests/incremental/ich_resolve_results.rs

## Purpose
Check that the hash for `mod3::bar` changes when we change the `use` to something different.

## Important APIs/Data Structures
- `fn test`
- `struct Foo`
- `fn in_expr`
- `fn in_type`
- `fn main`
- `mod mod1`
- `mod mod2`
- `mod mod3`

## Control Flow
- `cfg` appears 7 times
- `rustc_clean` appears 4 times
- `for` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use mod1::Foo`
- `use test`
- `use mod2::Foo`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: rpass1 rpass2 rpass3`; `compile-flags: -Z query-dep-graph`; `ignore-backends: gcc`.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- Reuse assertions are coupled to rustc query or codegen partition names.

## Test/Build Signals
- directive `revisions: rpass1 rpass2 rpass3`
- directive `compile-flags: -Z query-dep-graph`
- directive `ignore-backends: gcc`
- feature gates: `rustc_attrs`
- contains 4 `#[rustc_clean]` assertions

