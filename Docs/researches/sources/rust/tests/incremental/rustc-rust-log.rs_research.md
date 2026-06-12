# Research: sources/rust/tests/incremental/rustc-rust-log.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: This test is just checking that we won't ICE if logging is turned on; don't bother trying to compare that (copious) output.

## Important APIs/Data Structures
- Defined items: function `main`.
- Function surface: `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `that`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.
- Conditional compilation is part of the flow through `rpass1`, `rpass2`.

## Dependencies
- Auxiliary builds referenced by directives: `rustc-rust-log-aux.rs`.

## Integration Points
- revisions: revisions: rpass1 rpass2
- aux-build: aux-build: rustc-rust-log-aux.rs
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions: rpass1 rpass2; dont-check-compiler-stdout; dont-check-compiler-stderr; aux-build: rustc-rust-log-aux.rs; rustc-env:RUSTC_LOG=debug; ignore-backends: gcc.
