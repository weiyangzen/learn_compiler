# Research: sources/rust/tests/incremental/issue-79661-missing-def-path-hash.rs

## Purpose
Regression test for issue #79661 We were failing to copy over a DefPathHash->DefId mapping from the old incremental cache to the new incremental cache when we ended up forcing a query. As a result, a subsequent unchanged incremental run would crash due to the missing mapping

## Important APIs/Data Structures
- `struct Outer`
- `fn main`

## Control Flow
- `for` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- external crate `issue_79661`
- `use issue_79661::Wrapper`
- test directive `aux-build:issue-79661.rs`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `aux-build:issue-79661.rs`; `revisions: rpass1 rpass2 rpass3`; `ignore-backends: gcc`.
- It participates in a multi-crate test through extern crate loading or `aux-build` metadata.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- Auxiliary crate metadata loading is behavior under test, not incidental scaffolding.

## Test/Build Signals
- directive `aux-build:issue-79661.rs`
- directive `revisions: rpass1 rpass2 rpass3`
- directive `ignore-backends: gcc`

