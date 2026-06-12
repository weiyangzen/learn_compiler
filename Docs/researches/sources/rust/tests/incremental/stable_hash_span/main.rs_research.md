# Research: sources/rust/tests/incremental/stable_hash_span/main.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on span, source-location, and stable-hash behavior under incremental compilation. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: This test makes sure that it doesn't make a difference in which order we are adding source files to the source_map. The order affects the BytePos values of the spans and this test makes sure that we handle them correctly by hashing

## Important APIs/Data Structures
- Defined items: function `main`.
- Function surface: `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `feature`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.

## Dependencies
- Local modules declared: `auxiliary`.
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions:rpass1 rpass2
- compile-flags: compile-flags: -g -Z query-dep-graph
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions:rpass1 rpass2; compile-flags: -g -Z query-dep-graph; ignore-backends: gcc.
