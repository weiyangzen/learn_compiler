# Research: sources/rust/tests/incremental/unchecked_clean.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: Sanity check for the dirty-clean system. We add #[rustc_clean] attributes in places that are not checked and make sure that this causes an error.

## Important APIs/Data Structures
- Defined items: struct `_Struct`.
- Function surface: `main`.
- Type and value anchors: `_Struct`.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `allow`, `feature`, `rustc_clean`.
- Revision gates drive alternate compiler states: `rpass1`, `bfail2`.

## Dependencies
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions: rpass1 bfail2
- compile-flags: compile-flags: -Z query-dep-graph
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions: rpass1 bfail2; compile-flags: -Z query-dep-graph; ignore-backends: gcc.
