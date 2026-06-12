# Research: sources/rust/tests/incremental/source_loc_macros.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on span, source-location, and stable-hash behavior under incremental compilation. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: This test makes sure that different expansions of the file!(), line!(), column!() macros get picked up by the incr. comp. hash.

## Important APIs/Data Structures
- Defined items: function `line_same`; function `col_same`; function `file_same`; function `line_different`; function `col_different`; function `main`.
- Function surface: `line_same`, `col_same`, `file_same`, `line_different`, `col_different`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `line_same`, `col_same`, `file_same`, `line_different`, `col_different`, `main`.
- Notable call-like expressions or macro invocations include `file`, `line`, `column`, `feature`, `rustc_clean`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.
- Conditional compilation is part of the flow through `rpass1`, `rpass2`.

## Dependencies
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions:rpass1 rpass2
- compile-flags: compile-flags: -Z query-dep-graph
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions:rpass1 rpass2; compile-flags: -Z query-dep-graph; ignore-backends: gcc.
