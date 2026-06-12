# Research: sources/rust/tests/incremental/remove-private-item-cross-crate/main.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: Test that we are able to reuse `main` even though a private item was removed from the root module of crate`a`.

## Important APIs/Data Structures
- Defined items: function `main`.
- Function surface: `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `feature`, `rustc_partition_reused`, `foo`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.

## Dependencies
- External crates: `a`.
- Auxiliary builds referenced by directives: `a.rs`.
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions:rpass1 rpass2
- compile-flags: compile-flags: -Zquery-dep-graph
- aux-build: aux-build:a.rs
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions:rpass1 rpass2; aux-build:a.rs; compile-flags: -Zquery-dep-graph; ignore-backends: gcc.
