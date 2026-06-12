# Research: sources/rust/tests/incremental/lto-in-linker.rs

## Purpose
Incremental compiler regression fixture for `lto-in-linker`.

## Important APIs/Data Structures
- `fn foo`

## Control Flow
- `cfg` appears 1 time
- `rustc_partition_reused` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: bpass1 bpass2`; `compile-flags: -Z query-dep-graph --crate-type rlib -C linker-plugin-lto -O`; `no-prefer-dynamic`.

## Risks
- Reuse assertions are coupled to rustc query or codegen partition names.

## Test/Build Signals
- directive `revisions: bpass1 bpass2`
- directive `compile-flags: -Z query-dep-graph --crate-type rlib -C linker-plugin-lto -O`
- directive `no-prefer-dynamic`
- feature gates: `rustc_attrs`
- uses rustc codegen partition reuse/codegen assertions

