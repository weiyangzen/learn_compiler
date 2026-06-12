# Research: sources/rust/tests/incremental/issue-79890-imported-crates-changed.rs

## Purpose
Tests that we don't ICE when the set of imported crates changes

## Important APIs/Data Structures
- No substantial public API is exported; the file is mainly a compiletest fixture with attributes and revision gates.

## Control Flow
- `cfg` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- test directive `aux-build:issue-79890.rs`
- test directive `compile-flags:--extern issue_79890 --test`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `aux-build:issue-79890.rs`; `revisions:rpass1 rpass2 rpass3`; `compile-flags:--extern issue_79890 --test`; `edition:2018`; `ignore-backends: gcc`.
- It participates in a multi-crate test through extern crate loading or `aux-build` metadata.

## Risks
- Auxiliary crate metadata loading is behavior under test, not incidental scaffolding.

## Test/Build Signals
- directive `aux-build:issue-79890.rs`
- directive `revisions:rpass1 rpass2 rpass3`
- directive `compile-flags:--extern issue_79890 --test`
- directive `edition:2018`
- directive `ignore-backends: gcc`

