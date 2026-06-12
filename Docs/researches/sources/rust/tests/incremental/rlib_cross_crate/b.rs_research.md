# Research: sources/rust/tests/incremental/rlib_cross_crate/b.rs

## Purpose
This auxiliary crate/module is an incremental-compilation regression test focused on cross-crate incremental compilation dependency tracking. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: Same test as `type_alias_cross_crate`, but with `no-prefer-dynamic`, ensuring that we test what happens when we build rlibs (before we were only testing dylibs, which meant we

## Important APIs/Data Structures
- Defined items: function `use_x`; function `use_y`; function `main`.
- Function surface: `use_x`, `use_y`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `use_x`, `use_y`, `main`.
- Notable call-like expressions or macro invocations include `rlibs`, `feature`, `rustc_clean`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`, `rpass3`.

## Dependencies
- External crates: `a`.
- Auxiliary builds referenced by directives: `a.rs`.
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions:rpass1 rpass2 rpass3
- compile-flags: compile-flags: -Z query-dep-graph
- aux-build: aux-build:a.rs
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: aux-build:a.rs; revisions:rpass1 rpass2 rpass3; no-prefer-dynamic; compile-flags: -Z query-dep-graph; ignore-backends: gcc.
