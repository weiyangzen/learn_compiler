# Research: sources/rust/tests/incremental/hygiene/load_cached_hygiene.rs

## Purpose
This tests the following scenario 1. A foreign crate is compiled with incremental compilation. This causes hygiene information to be saved to the incr cache. 2. One function is the foreign crate is modified. This causes the optimized mir for an unmodified function to be loaded from the incremental cache and written out to the crate metadata. 3. In the process of loading and writing out this function's MIR, we load hygiene information from the incremental cache and write it to our metadata. 4. This hygiene informati

## Important APIs/Data Structures
- `fn unchanged`
- `fn changed`
- `fn main`
- `mod call_unchanged_function`
- `mod call_changed_function`

## Control Flow
- `cfg` appears 2 times
- `rustc_partition_reused` appears 1 time
- `rustc_partition_codegened` appears 1 time
- `for` appears 2 times
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- external crate `cached_hygiene`
- test directive `aux-build:cached_hygiene.rs`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions:rpass1 rpass2`; `compile-flags: -Z query-dep-graph`; `aux-build:cached_hygiene.rs`; `ignore-backends: gcc`.
- It participates in a multi-crate test through extern crate loading or `aux-build` metadata.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- Auxiliary crate metadata loading is behavior under test, not incidental scaffolding.
- Reuse assertions are coupled to rustc query or codegen partition names.

## Test/Build Signals
- directive `revisions:rpass1 rpass2`
- directive `compile-flags: -Z query-dep-graph`
- directive `aux-build:cached_hygiene.rs`
- directive `ignore-backends: gcc`
- feature gates: `rustc_attrs`
- uses rustc codegen partition reuse/codegen assertions

