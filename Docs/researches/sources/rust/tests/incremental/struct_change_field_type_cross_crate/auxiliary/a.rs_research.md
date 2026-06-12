# Research: sources/rust/tests/incremental/struct_change_field_type_cross_crate/auxiliary/a.rs

## Purpose
This auxiliary crate/module is an incremental-compilation regression test focused on cross-crate incremental compilation dependency tracking. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended.

## Important APIs/Data Structures
- Defined items: struct `X`; struct `X`; struct `EmbedX`; struct `Y`.
- Function surface: None visible in this file.
- Type and value anchors: `X`, `EmbedX`, `Y`.

## Control Flow
- Conditional compilation is part of the flow through `rpass1`, `rpass2`.

## Dependencies
- Crate attributes include `crate_type="rlib"`.

## Integration Points
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- No explicit harness directive was found in this file; it likely participates as an auxiliary crate/module compiled by a neighboring test.
