# Research: sources/rust/tests/incremental/struct_change_field_type_cross_crate/b.rs

## Purpose
This auxiliary crate/module is an incremental-compilation regression test focused on cross-crate incremental compilation dependency tracking. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended.

## Important APIs/Data Structures
- Defined items: function `use_x`; function `use_embed_x`; function `use_y`; function `main`.
- Function surface: `use_x`, `use_embed_x`, `use_y`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `use_x`, `use_embed_x`, `use_y`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `rustc_clean`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.

## Dependencies
- `use` imports: `a::*`.
- External crates: `a`.
- Auxiliary builds referenced by directives: `a.rs`.
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions:rpass1 rpass2
- compile-flags: compile-flags: -Z query-dep-graph
- aux-build: aux-build:a.rs
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: aux-build:a.rs; revisions:rpass1 rpass2; compile-flags: -Z query-dep-graph; ignore-backends: gcc.
