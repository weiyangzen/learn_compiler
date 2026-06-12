# Research: sources/rust/tests/incremental/rlib-lto.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended.

## Important APIs/Data Structures
- Defined items: type alias `rlib`.
- Function surface: `foo`.
- Type and value anchors: `rlib`.

## Control Flow
- Entry and helper functions: `foo`.
- Notable call-like expressions or macro invocations include `feature`, `rustc_partition_reused`.
- Revision gates drive alternate compiler states: `bpass1`, `bpass2`.

## Dependencies
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions: bpass1 bpass2
- compile-flags: compile-flags: -Z query-dep-graph --crate-type rlib -C lto
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions: bpass1 bpass2; compile-flags: -Z query-dep-graph --crate-type rlib -C lto.
