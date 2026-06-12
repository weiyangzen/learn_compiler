# Research: sources/rust/tests/incremental/remove_source_file/main.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: This test case makes sure that the compiler doesn't crash due to a failing table lookup when a source file is removed. Note that we specify -g so that the SourceFiles actually get referenced by the

## Important APIs/Data Structures
- Defined items: function `foo`.
- Function surface: `foo`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `foo`.
- Notable call-like expressions or macro invocations include `FIXME`, `print_hello`.
- Revision gates drive alternate compiler states: `bpass1`, `bpass2`.
- Conditional compilation is part of the flow through `bpass1`, `bpass2`.

## Dependencies
- Local modules declared: `auxiliary`.
- Crate attributes include `crate_type= "rlib"`.

## Integration Points
- revisions: revisions: bpass1 bpass2
- compile-flags: compile-flags: -Z query-dep-graph -g
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions: bpass1 bpass2; compile-flags: -Z query-dep-graph -g.
