# Research: sources/rust/tests/incremental/krate-inherent.rs

## Purpose
FIXME(#62277): could be check-pass?

## Important APIs/Data Structures
- `struct Foo`
- `fn foo`
- `fn method`
- `fn bar`
- `mod x`
- `impl Foo`

## Control Flow
- `cfg` appears 2 times
- `rustc_partition_reused` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: bpass1 bpass2`; `compile-flags: -Z query-dep-graph`; `ignore-backends: gcc`.

## Risks
- Reuse assertions are coupled to rustc query or codegen partition names.

## Test/Build Signals
- directive `revisions: bpass1 bpass2`
- directive `compile-flags: -Z query-dep-graph`
- directive `ignore-backends: gcc`
- feature gates: `rustc_attrs`
- uses rustc codegen partition reuse/codegen assertions

