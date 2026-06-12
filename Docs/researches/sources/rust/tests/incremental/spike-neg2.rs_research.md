# Research: sources/rust/tests/incremental/spike-neg2.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: A variant of the first "spike" test that serves to test the `rustc_partition_reused` and `rustc_partition_codegened` tests. Here we change and say that the `y` module will be codegened (when

## Important APIs/Data Structures
- Defined items: struct `X`.
- Function surface: `make`, `new`, `sum`, `assert_sum`, `main`.
- Type and value anchors: `X`.

## Control Flow
- Entry and helper functions: `make`, `new`, `sum`, `assert_sum`, `main`.
- Notable call-like expressions or macro invocations include `codegened`, `fail`, `feature`, `rustc_partition_reused`, `rustc_partition_codegened`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.
- Conditional compilation is part of the flow through `rpass1`, `rpass2`.

## Dependencies
- `use` imports: `x`.
- Local modules declared: `x`, `y`.
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions:rpass1 rpass2
- compile-flags: compile-flags: -Z query-dep-graph
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: should-fail (because an error will be reported, and hence the; revisions:rpass1 rpass2; should-fail; compile-flags: -Z query-dep-graph.
