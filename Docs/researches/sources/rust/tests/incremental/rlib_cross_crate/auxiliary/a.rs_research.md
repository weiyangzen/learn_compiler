# Research: sources/rust/tests/incremental/rlib_cross_crate/auxiliary/a.rs

## Purpose
This auxiliary crate/module is an incremental-compilation regression test focused on cross-crate incremental compilation dependency tracking. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: this version doesn't actually change anything:

## Important APIs/Data Structures
- Defined items: type alias `X`; type alias `X`; type alias `X`; type alias `Y`.
- Function surface: None visible in this file.
- Type and value anchors: `X`, `Y`.

## Control Flow
- Conditional compilation is part of the flow through `rpass1`, `rpass2`, `rpass3`.

## Dependencies
- Crate attributes include `crate_type="rlib"`.

## Integration Points
- compile-flags: compile-flags: -Z query-dep-graph
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: no-prefer-dynamic; compile-flags: -Z query-dep-graph.
