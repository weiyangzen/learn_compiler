# Research: sources/rust/tests/incremental/ich_nested_items.rs

## Purpose
Check that the hash of `foo` doesn't change just because we ordered the nested items (or even added new ones). FIXME(#62277): could be check-pass?

## Important APIs/Data Structures
- `fn foo`
- `fn baz`
- `fn bar`
- `fn bap`

## Control Flow
- `cfg` appears 4 times
- `rustc_clean` appears 2 times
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
- contains 2 `#[rustc_clean]` assertions

