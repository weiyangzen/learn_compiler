# Research: sources/rust/tests/incremental/issue-92163-missing-sourcefile/issue_92163_main.rs

## Purpose
Regression test for issue #92163 Under certain circumstances, we may end up trying to decode a foreign `Span` from the incremental cache, without previously having imported the `SourceFile`s from the owning crate. This can happen if the `Span` comes from a transitive dependency (so we never try to resolve items from the crate during expansion/resolution). Previously, this would result in an ICE, since we would not have loaded the corresponding `SourceFile` for the `StableSourceFileId` we decoded. This test verifies

## Important APIs/Data Structures
- `struct Outer`
- `fn use_it`
- `fn main`
- `impl Outer`

## Control Flow
- `if` appears 1 time
- `for` appears 4 times
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- external crate `second_crate`
- test directive `aux-build:first_crate.rs`
- test directive `aux-build:second_crate.rs`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `aux-build:first_crate.rs`; `aux-build:second_crate.rs`; `revisions:rpass1 rpass2`; `ignore-backends: gcc`.
- It participates in a multi-crate test through extern crate loading or `aux-build` metadata.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- Auxiliary crate metadata loading is behavior under test, not incidental scaffolding.

## Test/Build Signals
- directive `aux-build:first_crate.rs`
- directive `aux-build:second_crate.rs`
- directive `revisions:rpass1 rpass2`
- directive `ignore-backends: gcc`

