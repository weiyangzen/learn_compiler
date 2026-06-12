# Research: sources/rust/tests/incremental/hygiene/auxiliary/cached_hygiene.rs

## Purpose
We use #[inline(always)] to ensure that the downstream crate will always load the MIR for these functions

## Important APIs/Data Structures
- `fn changed_fn`
- `fn unchanged_fn`
- `macro_rules! first_macro`
- `macro_rules! print_loc`

## Control Flow
- `cfg` appears 3 times
- `rustc_clean` appears 2 times
- `for` appears 1 time
- `panic` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions:rpass1 rpass2`; `compile-flags: -Z query-dep-graph`.

## Risks
- Reuse assertions are coupled to rustc query or codegen partition names.

## Test/Build Signals
- directive `revisions:rpass1 rpass2`
- directive `compile-flags: -Z query-dep-graph`
- feature gates: `rustc_attrs`
- contains 2 `#[rustc_clean]` assertions

