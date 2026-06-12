# Research: sources/rust/tests/incremental/issue-85197-invalid-span/invalid_span_main.rs

## Purpose
This issue has several different parts. The high level idea is: 1. We create an 'invalid' span with the help of the `respan` proc-macro, The compiler attempts to prevent the creation of invalid spans by refusing to join spans with different `SyntaxContext`s. We work around this by applying the same `SyntaxContext` to the span of every token, using `Span::resolved_at` 2. We using this invalid span in the body of a function, causing it to get encoded into the `optimized_mir` 3. We call the function from a different c

## Important APIs/Data Structures
- `fn main`

## Control Flow
- Control flow is minimal; the fixture mainly depends on declarations, attributes, and revision-gated definitions.
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- external crate `invalid_span_helper_lib`
- test directive `aux-build:invalid-span-helper-lib.rs`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: rpass1 rpass2`; `aux-build:invalid-span-helper-lib.rs`; `ignore-backends: gcc`.
- It participates in a multi-crate test through extern crate loading or `aux-build` metadata.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- Auxiliary crate metadata loading is behavior under test, not incidental scaffolding.

## Test/Build Signals
- directive `revisions: rpass1 rpass2`
- directive `aux-build:invalid-span-helper-lib.rs`
- directive `ignore-backends: gcc`

