# Research: sources/rust/tests/incremental/krate-inlined.rs

## Purpose
Regr. test that using HIR inlined from another krate does *not* add a dependency from the local hir_crate node. We can't easily test that directly anymore, so now we test that we get reuse.

## Important APIs/Data Structures
- `fn main`
- `fn method`
- `mod x`

## Control Flow
- `cfg` appears 2 times
- `rustc_partition_reused` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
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
- uses rustc codegen partition reuse/codegen assertions

