# Research: sources/rust/tests/incremental/link_order/main.rs

## Purpose
Tests that re-ordering the `-l` arguments used when compiling an external dependency does not lead to an 'unstable fingerprint' error.

## Important APIs/Data Structures
- `fn main`

## Control Flow
- Control flow is minimal; the fixture mainly depends on declarations, attributes, and revision-gated definitions.
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- external crate `my_lib`
- test directive `aux-build:my_lib.rs`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `aux-build:my_lib.rs`; `revisions: bfail1 bfail2`; `compile-flags:-Z query-dep-graph`; `ignore-backends: gcc`.
- It participates in a multi-crate test through extern crate loading or `aux-build` metadata.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- Failing revisions make diagnostic text and error span comments part of the test contract.
- Auxiliary crate metadata loading is behavior under test, not incidental scaffolding.

## Test/Build Signals
- directive `aux-build:my_lib.rs`
- directive `revisions: bfail1 bfail2`
- directive `compile-flags:-Z query-dep-graph`
- directive `ignore-backends: gcc`
- expected diagnostics: `linking with`

