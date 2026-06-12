# Research: sources/rust/tests/incremental/issue-85197-invalid-span/auxiliary/invalid-span-helper-lib.rs

## Purpose
Invoke a macro from a different file - this allows us to get tokens with spans from different files

## Important APIs/Data Structures
- `mod invalid_span_helper_mod`

## Control Flow
- Control flow is minimal; the fixture mainly depends on declarations, attributes, and revision-gated definitions.
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- external crate `respan`
- test directive `proc-macro: respan.rs`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `proc-macro: respan.rs`; `revisions: rpass1 rpass2`.
- It participates in a multi-crate test through extern crate loading or `aux-build` metadata.

## Risks
- Proc-macro span construction and crate loading are central to the regression setup.
- Auxiliary crate metadata loading is behavior under test, not incidental scaffolding.

## Test/Build Signals
- directive `proc-macro: respan.rs`
- directive `revisions: rpass1 rpass2`

