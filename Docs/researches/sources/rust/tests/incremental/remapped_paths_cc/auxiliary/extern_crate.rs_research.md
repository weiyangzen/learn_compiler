# Research: sources/rust/tests/incremental/remapped_paths_cc/auxiliary/extern_crate.rs

## Purpose
This auxiliary crate/module is an incremental-compilation regression test focused on cross-crate incremental compilation dependency tracking. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended.

## Important APIs/Data Structures
- Defined items: function `inline_fn`.
- Function surface: `inline_fn`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `inline_fn`.
- Notable call-like expressions or macro invocations include `feature`, `inline`.

## Dependencies
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- compile-flags: [rpass1] compile-flags: -g; [rpass2] compile-flags: -g; [rpass3] compile-flags: -g --remap-path-prefix={{src-base}}=/the/src
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: [rpass1] compile-flags: -g; [rpass2] compile-flags: -g; [rpass3] compile-flags: -g --remap-path-prefix={{src-base}}=/the/src.
