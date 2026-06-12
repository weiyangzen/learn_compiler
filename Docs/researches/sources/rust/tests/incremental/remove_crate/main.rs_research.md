# Research: sources/rust/tests/incremental/remove_crate/main.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: Test that removing an upstream crate does not cause any trouble.

## Important APIs/Data Structures
- Defined items: function `main`; function `foo`.
- Function surface: `main`, `foo`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `main`, `foo`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.
- Conditional compilation is part of the flow through `rpass1`, `rpass2`.

## Dependencies
- External crates: `extern_crate`.
- Auxiliary builds referenced by directives: `extern_crate.rs`.

## Integration Points
- revisions: revisions:rpass1 rpass2
- aux-build: aux-build:extern_crate.rs
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions:rpass1 rpass2; aux-build:extern_crate.rs; ignore-backends: gcc.
