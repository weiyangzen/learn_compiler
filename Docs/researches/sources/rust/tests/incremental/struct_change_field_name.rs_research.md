# Research: sources/rust/tests/incremental/struct_change_field_name.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental recompilation after struct shape changes. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: Test incremental compilation tracking where we change field names in between revisions (hashing should be stable).

## Important APIs/Data Structures
- Defined items: struct `X`; struct `X`; struct `EmbedX`; struct `Y`.
- Function surface: `use_x`, `use_embed_x`, `use_y`, `main`.
- Type and value anchors: `X`, `EmbedX`, `Y`.

## Control Flow
- Entry and helper functions: `use_x`, `use_embed_x`, `use_y`, `main`.
- Notable call-like expressions or macro invocations include `revisions`, `feature`, `allow`, `rustc_clean`.
- Revision gates drive alternate compiler states: `rpass1`, `bfail2`.
- Conditional compilation is part of the flow through `rpass1`, `bfail2`.

## Dependencies
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions: rpass1 bfail2
- compile-flags: compile-flags: -Z query-dep-graph; [bfail2] compile-flags: -Z query-dep-graph -Z assert-incr-state=loaded
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions: rpass1 bfail2; compile-flags: -Z query-dep-graph; [bfail2] compile-flags: -Z query-dep-graph -Z assert-incr-state=loaded.
