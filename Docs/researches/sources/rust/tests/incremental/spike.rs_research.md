# Research: sources/rust/tests/incremental/spike.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: A first "spike" for incremental compilation: here, we change the content of the `make` function, and we find that we can reuse the `y` module entirely (but not the `x` module).

## Important APIs/Data Structures
- Defined items: struct `X`.
- Function surface: `make`, `new`, `sum`, `assert_sum`, `main`.
- Type and value anchors: `X`.

## Control Flow
- Entry and helper functions: `make`, `new`, `sum`, `assert_sum`, `main`.
- Notable call-like expressions or macro invocations include `entirely`, `feature`, `rustc_partition_reused`, `rustc_partition_codegened`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.
- Conditional compilation is part of the flow through `rpass1`, `rpass2`.

## Dependencies
- `use` imports: `x`.
- Local modules declared: `x`, `y`.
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
