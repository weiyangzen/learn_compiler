# Research: sources/rust/tests/incremental/spans_significant_w_panic.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on span, source-location, and stable-hash behavior under incremental compilation. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: This test makes sure that just changing a definition's location in the source file also changes its incr. comp. hash, if debuginfo is enabled.

## Important APIs/Data Structures
- Defined items: function `main`.
- Function surface: `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `feature`, `rustc_partition_codegened`, `black_box`, `rustc_clean`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.
- Conditional compilation is part of the flow through `rpass1`, `rpass2`.

## Dependencies
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions:rpass1 rpass2
- compile-flags: compile-flags: -C overflow-checks=on -Z query-dep-graph
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.
- Panic strategy or unwind behavior is part of the observable signal; build flags and target support matter.

## Test/Build Signals
- Compiletest directives present: revisions:rpass1 rpass2; compile-flags: -C overflow-checks=on -Z query-dep-graph; ignore-backends: gcc.
