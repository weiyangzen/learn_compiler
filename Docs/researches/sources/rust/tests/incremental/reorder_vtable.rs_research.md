# Research: sources/rust/tests/incremental/reorder_vtable.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: This test case makes sure re-order the methods in a vtable will trigger recompilation of codegen units that instantiate it. See https://github.com/rust-lang/rust/issues/89598

## Important APIs/Data Structures
- Defined items: trait `Foo`; `impl Foo for u32`.
- Function surface: `method1`, `method2`, `main`, `foo`.
- Type and value anchors: `Foo`.

## Control Flow
- Entry and helper functions: `method1`, `method2`, `main`, `foo`.
- Notable call-like expressions or macro invocations include `it`, `assert_eq`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.
- Conditional compilation is part of the flow through `rpass1`, `rpass2`.

## Dependencies
- Local modules declared: `mod1`.

## Integration Points
- revisions: revisions:rpass1 rpass2
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions:rpass1 rpass2; ignore-backends: gcc.
