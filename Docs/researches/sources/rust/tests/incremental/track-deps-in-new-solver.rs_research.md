# Research: sources/rust/tests/incremental/track-deps-in-new-solver.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended.

## Important APIs/Data Structures
- Defined items: trait `Future`; struct `S`; struct `Error`; struct `Error`; type alias `Error`; type alias `Error`; `impl Future for S`.
- Function surface: `poll`, `main`.
- Type and value anchors: `Future`, `S`, `Error`.

## Control Flow
- Entry and helper functions: `poll`, `main`.
- Notable call-like expressions or macro invocations include `allow`, `todo`, `Error`.
- Revision gates drive alternate compiler states: `cpass1`, `cpass2`.
- Conditional compilation is part of the flow through `cpass1`, `cpass2`.

## Dependencies
- Crate attributes include `allow(dead_code)`.

## Integration Points
- revisions: revisions: cpass1 cpass2
- compile-flags: compile-flags: -Znext-solver
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions: cpass1 cpass2; compile-flags: -Znext-solver.
