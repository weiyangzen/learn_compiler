# Research: sources/rust/tests/incremental/spans_in_type_debuginfo.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on debug-info-sensitive MIR behavior. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: Test that moving a type definition within a source file does not affect re-compilation.

## Important APIs/Data Structures
- Defined items: struct `X`; struct `X`; enum `X`; enum `X`; type alias `definition`.
- Function surface: `foo`, `main`.
- Type and value anchors: `X`, `definition`.

## Control Flow
- Entry and helper functions: `foo`, `main`.
- Notable call-like expressions or macro invocations include `rustc_partition_reused`, `feature`, `B`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.
- Conditional compilation is part of the flow through `rpass1`, `rpass2`.

## Dependencies
- Local modules declared: `structs`, `enums`.
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions:rpass1 rpass2
- compile-flags: compile-flags: -Z query-dep-graph -g
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions:rpass1 rpass2; compile-flags: -Z query-dep-graph -g; ignore-backends: gcc.
